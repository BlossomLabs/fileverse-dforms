# dForms Technical Specification

## 1. System Overview
dForms is a decentralized form application built on the **Fileverse** stack. It decouples the **Form Definition** (schema) from the **Data Storage** (responses).

*   **Form Definition**: A static YAML file stored on immutable storage (IPFS/Arweave).
*   **Data Storage**: A private **DSheet** (Decentralized Spreadsheet) powered by **Yjs** (CRDTs).
*   **Network**: Peer-to-peer synchronization via WebRTC, with persistence to IPFS/Arweave.

## 2. Architecture

### 2.1 Storage Layer
The system uses a "Split Storage" pattern:

1.  **Immutable Schema (The Form)**:
    *   Stored as a YAML file on IPFS/Arweave.
    *   Content-addressed (CID).
    *   Updates require a new deployment (new CID), similar to deploying a new immutable contract.

2.  **Mutable State (The Responses)**:
    *   Stored in a DSheet.
    *   **Technology**: Yjs (CRDT) over WebRTC.
    *   **Structure**: Append-only log of rows.
    *   **Encryption**: Private DSheets are encrypted. Only authorized wallets (Admins) hold the decryption keys.

### 2.2 Data Flow
1.  **Form Creation**:
    *   Admin defines schema (questions, types).
    *   Client generates YAML.
    *   Client creates a new target DSheet (or links existing).
    *   Client uploads YAML to IPFS -> Returns `FormCID`.
2.  **Form Submission**:
    *   User visits `dforms.app/view/<FormCID>`.
    *   Client fetches YAML from IPFS.
    *   Client initializes a "Headless" Yjs connection to the `targetDsheetId`.
    *   User signs payload (optional, for auth).
    *   Client pushes a new row to the Yjs document.
    *   Updates propagate via WebRTC to other peers (Admins/Storage Nodes).

## 3. Data Structures

### 3.1 Form Specification (YAML)
The YAML file serves as the schema definition.

```yaml
id: "uuid-v4"
title: "Protocol Feedback"
description: "Feedback for v2 governance proposal."
targetDsheetId: "dsheet-uuid-secret-key" # The Yjs Room ID
accessControl:
  mode: "public_write" # or "whitelist"
  admins: ["0x123..."] # Wallets with read access to the DSheet
fields:
  - id: "q1"
    type: "text"
    label: "Wallet Address"
    mapping: { column: 0 } # Maps to Column A in the DSheet
  - id: "q2"
    type: "single-select"
    label: "Vote"
    options: ["For", "Against", "Abstain"]
    mapping: { column: 1 } # Maps to Column B
```

### 3.2 Response Storage (Yjs Model)
The DSheet uses a specific Yjs data structure:
*   **Type**: `Y.Array<Sheet>`
*   **Sheet Structure**:
    ```typescript
    interface Sheet {
      id: string;
      celldata: Cell[]; // Sparse array of cells
      // ... metadata
    }
    ```
*   **Submission**: A submission is simply an `insert` operation into the `celldata` of the target sheet.

## 4. Implementation Strategy

### 4.1 Headless DSheet Client
We need to decouple the DSheet logic from the React UI to allow lightweight submissions.

*   **Current State**: `useEditorSync` and `useEditorData` are tightly coupled to React hooks.
*   **Requirement**: Extract a `DSheetClient` class.
    ```typescript
    class DSheetClient {
      constructor(dsheetId: string, options: ClientOptions);
      async connect();
      async addRow(data: Record<string, any>);
      async disconnect();
    }
    ```

### 4.2 Form Builder (Admin UI)
*   **Stack**: React + Fileverse SDK.
*   **Functionality**:
    *   Visual editor for YAML generation.
    *   "Deploy" action:
        1.  `fileverse.createDSheet()` -> gets `dsheetId`.
        2.  `fileverse.upload(yaml)` -> gets `ipfsCid`.

### 4.3 Form Viewer (User UI)
*   **Stack**: React.
*   **Functionality**:
    *   Route: `/view/:cid`.
    *   `useEffect`: Fetch YAML from IPFS gateway.
    *   Render generic inputs based on `fields` array.
    *   `onSubmit`: Instantiate `DSheetClient` and push data.

## 5. Security & Access Control
*   **Write Access**:
    *   Public Forms: Open WebRTC connection.
    *   Gated Forms: Require SIWE (Sign-In with Ethereum) signature. The DSheet client validates the signature before accepting the Yjs update (requires custom Yjs auth provider or server-side validation if using a relay).
*   **Read Access**:
    *   The `targetDsheetId` acts as a capability token.
    *   For true privacy, the DSheet content is encrypted. The Form Viewer only needs the *Public Key* to encrypt responses. The Admins use their *Private Key* to decrypt rows.

## 6. Development Roadmap
1.  **Prototype Core**: Write a Node.js script that manually pushes a row to a DSheet using `yjs` and `y-webrtc`.
2.  **Frontend - Viewer**: Build the Form Viewer component that renders from a hardcoded YAML.
3.  **Frontend - Builder**: Build the UI to generate the YAML.

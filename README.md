# India Post Accessibility Audit

Report: [docs/audit-report.md](docs/audit-report.md)

## Folders
- client: screens the user sees
- server: handles requests and data
- docs: audit report and screenshots
- tests: checks that features work

## Local setup
This is a project skeleton with no app code yet.
Clone the repository and open the folder in a code editor.

## Boundaries
The client talks to the server only through an API.
The server alone handles data.

## First vertical slice (planned)
Parcel tracking: the user enters a tracking number,
the client sends it to the server, and the server
returns a sample status.

## Architecture tree
```
indiapost-audit/
├── client/
├── server/
├── docs/
│   ├── audit-report.md
│   └── screenshots/
├── tests/
└── README.md
```

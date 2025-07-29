```mermaid
flowchart TD
    A[MID registration phase] --> B[Data]
    B --> C[Upload Tool]
    C --> D[MD definition]
    D --> E[Upload Data]
    E --> F[Check Conformity]
    F -->|Yes| G[Purvular Attribute Titles]
    G --> H[All Post-it-Content and test attributes]
    H --> I[Submit by Autor]
    F -->|No| J[OS Check]
    J -->|Yes| K[Logout To Get]
    J -->|No| L[OK]
    K -->|No| M[Yes]
    M --> N[Add or Remove TextScripts (embedded on)]
    N --> O[Offer manual, lower automated]
    O --> P[Password]
```
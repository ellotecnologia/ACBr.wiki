# Diagrama

```mermaid
classDiagram
  TACBrPixCD --> TACBrPSP
  TACBrPSP <|-- TACBrPSPCertificate
  TACBrComponent <|-- TACBrPSP
  TACBrPSPCertificate <|-- TACBrPSPSicredi
  TACBrPSPCertificate <|-- TACBrPSPSicoob
  TACBrPSPCertificate <|-- TACBrPSPSantander
```
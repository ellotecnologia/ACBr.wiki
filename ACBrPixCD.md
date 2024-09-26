# Diagrama

```mermaid
classDiagram
  TACBrPixCD ..> TACBrPSP
  TACBrPSP <|-- TACBrPSPCertificate
  TACBrPSPCertificate <|-- TACBrPSPSicredi
  TACBrPSPCertificate <|-- TACBrPSPSicoob
  TACBrPSPCertificate <|-- TACBrPSPSantander
  TACBrPSPCertificate <|-- TACBrPSPItau
  TACBrPSPCertificate <|-- TACBrPSPInter
  TACBrPSPCertificate <|-- TACBrPSPPagSeguro
```
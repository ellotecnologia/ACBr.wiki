# Diagrama

```mermaid
classDiagram
  class TACBrTEFAPIComum {
    -fpTEFAPIClass: TACBrTEFAPIComumClass;
  }
  TACBrTEFAPIComum <|-- TACBrTEFAPI
  TACBrTEFAPIComum ..> TACBrTEFAPIComumClass

  TACBrTEFAPIComumClass <|-- TACBrTEFAPIClass
  TACBrTEFAPIComumClass <|-- TACBrTEFAndroidPayGoClass
  TACBrTEFAPIComumClass <|-- TACBrTEFAndroidElginIDHClass
  TACBrTEFAPIComumClass <|-- TACBrTEFAndroidMSitefClass

  TACBrTEFAPIClass <|-- TACBrTEFAPIClassStoneAutoTEF
  TACBrTEFAPIClass <|-- TACBrTEFAPIClassElgin
  TACBrTEFAPIClass <|-- TACBrTEFAPIClassCliSiTef
  TACBrTEFAPIClass <|-- TACBrTEFAPIClassPayGoWeb
  TACBrTEFAPIComumClass <|-- TACBrTEFAPIClass
```
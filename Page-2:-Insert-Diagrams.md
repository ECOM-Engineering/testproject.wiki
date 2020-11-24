## Check, how to access this page
Yeah, new page appears on the sidebar 

And this will produce a flow chart using
[mermaid](https://mermaid-js.github.io/mermaid/#/):  
[Display directly in Chrome browser using addon](https://chrome.google.com/webstore/detail/mermaid-diagrams/phfcghedmopjadpojhmmaffjmfiakfil)

```mermaid
graph LR
A[Square Rect] -- Link text --> B((Circle))
A --> C(Round Rect)
B --> D{Rhombus}
C --> D
```

# Following Text is written using [Stack Edit](https://stackedit.io/app#) 
***Diagrams insert using mermaid***  
Use [AddOn for chrome](https://github.com/BackMarket/github-mermaid-extension) for direct displaying graph in github

```mermaid
sequenceDiagram
  participant ups as UPS_2
  participant usart
  participant ser as ups_serial.py
  participant py as ups_interface.py
  participant user
  note right of usart:usart locked access
  loop every second
    ups->>+usart: u?<cmd>
  end
  usart->>ser: u?<cmd>
  ser->>usart : >OK<cmd>
  usart->>-ups: >OK<cmd>
  loop 200ms
    user->>py : ecGetUPSValues()
  end
  py->>+usart : r?status
  usart->>ups: r?status
  ups->>usart : statusHex
  usart->>py: statusHex
  py->>usart : r?analog
  usart->>ups: r?analog
  ups->>usart : analog values
  usart->>-py: analog values
   py->>user : statusHex
  py->>user : analog values
```
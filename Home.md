# This is a Wiki Test
Edit Mode is Markdown
## Using git markdown editor
It looks **good**.

[Very Useful Markdown description ](https://www.markdownguide.org/basic-syntax/)  
[some editors](https://www.ionos.de/digitalguide/websites/web-entwicklung/markdown-editoren/)  
**Super**:  
[https://dillinger.io/](https://dillinger.io/)  
[Stack Edit](https://stackedit.io/app#)

## Test Lists
- one
- two
- three

two spaces or \ needed for line break:  
line 1  
line 2 <br>
line3 \
line 4

1. line 1  
1. line 2 <br>
1. line3 \
1. line 4

How to insert graphics?

![](https://github.com/ECOM-Klaus/testproject/blob/master/images/kopfzeile_1.png)

### Reducing image size possible using html

<img src="https://github.com/ECOM-Klaus/testproject/blob/master/images/kopfzeile_1.png" width="500">

## generate diagrams with
[Mermaid Live Editor](https://mermaid-js.github.io/mermaid-live-editor/ )
or directly with [Stack Edit](https://stackedit.io/app#)

### Following Text is written using [Stack Edit](https://stackedit.io/app#) 

## Insert diagrams using mermaid
Use [AddOn for chrome](https://github.com/BackMarket/github-mermaid-extension) for direct displaying graph in github

```mermaid
sequenceDiagram
  participant ups as UPS_2
  participant usart
  participant ser as ups_serial.py
  participant py as ups_interface.py
  note right of usart:usart locked access
  loop every second
    ups->>+usart: u?<cmd>
  end
  usart->>ser: u?<cmd>
  ser->>usart : >OK<cmd>
  usart->>-ups: >OK<cmd>
  py->>+usart : r?status
  usart->>ups: r?status
  ups->>usart : statusHex
  usart->>py: statusHex
  py->>usart : r?analog
  usart->>ups: r?analog
  ups->>usart : analog values
  usart->>-py: analog values

```
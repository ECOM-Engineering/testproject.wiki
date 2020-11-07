# This is a Wiki Test
Edit Mode is Markdown
## Using git markdown editor
It looks **good**.

[Useful Markdown description ](https://www.markdownguide.org/basic-syntax/)  
[some editors](https://www.ionos.de/digitalguide/websites/web-entwicklung/markdown-editoren/)  
**Super**:  
[https://dillinger.io/](https://dillinger.io/)  
[Stack Edit](https://stackedit.io/app#)


### Test Lists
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

## Insert diagrams using mermaid
Use [AddOn for chrome](https://github.com/BackMarket/github-mermaid-extension) for direct displaying graph in github

```mermaid
sequenceDiagram
    participant ups as UPS_2
	participant int as serial_Rx Tx
    participant ser as ups_serial.py
    participant py as ups_Interface.py
    ups->>int: u?<cmd>
    int->>ser: u?<cmd>
    ser->>int: >OK<cmd>
    int->>ups: >OK<cmd>
    py->>int: r?status
    int->>ups: r?status
    ups->>int: statusHex
    int->>py: statusHex
    py->>int: r?analog
    int->>ups: r?analog
	ups->>int: analog values
    int->>py: analog values

```
**Welcome to the py4html documentation or tutorial**
***

As of October 24th 2024, the work on the initial version of py4html is nearly completed and so the first fully functional version
of this Python web framework has already been made available to the [Python Package Index-PyPi](https://pypi.org/project/py4html/)
So you can now easily install this Python easy web dev framework using pip
***
**Installation**

`pip install py4html`

***

**A simple usage example**
***
Python code
```Python

from py4html import *

heading("sreehari and his sruthi",1)

division_begins("first",{"width":"33%","float":"left","background-color":"#FFF4A3"})

heading("Kerala",2)

paragraph("kerala is in India")

paragraph("kerala lies in south")

division_ends()


division_begins("second",{"width":"33%","float":"left","background-color":"#FFC0C7"})

heading("Northern Districts of Kerala",1)

ordered_list("kannur","kozhikode","wayanad")

division_ends()


division_begins("third",{"width":"33%","float":"left","background-color":"#D9EEE1"})

heading("Some states in India")

unordered_list("Gujarath","Rajasthan","Haryana")


division_ends()

```
**Web Page Generated**

![one](https://github.com/user-attachments/assets/5d95dece-bda5-4873-b2f4-4d6de407d480)

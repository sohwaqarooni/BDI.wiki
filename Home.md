##  Hello world python
### 0. Run a python script from bash

from cmd \
$vi shellScript

esc i\
`#!/bin/bash\
python3 $PYFILE //execute the file stored in PYFILE variable`\
esc :wq (Save the script)
\
from cmd $vi main.py\
`#!/usr/bin/python3 \ 
print(hello)`\

from cmd \
$export PYFILE=main.py\
$./shellScript\
hello
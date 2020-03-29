## 1. Run python code inline

from cdm\
$vi shellScript\

`#!/bin/bash
echo $PYCODE | python3`

from cmd\
$export PYCODE='print("hello:{}".format(88+10))'\
$./shellScript\
$hello:98

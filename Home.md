## Overview
It's a Django plugin available for openedx to use NodeBB discussion forum as its own discussion app.
It keeps edx sync with NodeBB to keep the discussion flow smooth.
Whenever a new user is created on edx side, the same user is created on NodeBB side
and the same goes for the courses as whenever a new course is created a new category is 
created on NodeBB side and privileges are managed using groups of NodeBB.
This plugin works in with the coordination of another plugin named nodebb-plugin-openedx-discussion which 
is installed on NodeBB side to complete all the workflow.

## Pre-requisites
- Running openedx instnace
- Running NodeBB instance

## Contributors
* [Danial Malik](https://github.com/danialmalik)
* [Hamza Farooq](https://github.com/HamzaIbnFarooq)
* [Hassan Tariq](https://github.com/imhassantariq)
* [Muhammad Umar Khan](https://github.com/mumarkhan999)
* [Muhammad Zeeshan](https://github.com/zee-pk)
* [Osama Arshad](https://github.com/asamolion)
* [Tehreem Sadat](https://github.com/tehreem-sadat)
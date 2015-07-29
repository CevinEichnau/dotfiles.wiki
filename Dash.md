[Back](https://github.com/CevinEichnau/dotfiles/wiki)

Type following commands

Open Dash with a search term

    # dash split // you can type more than one search term like # dash split funktion

Open Dash with a search term and a language

    # dash ruby split

Following languages are currently available:

- php
- ruby
- rails
- symfony
- java
- android

To add language edit the .alias file:

    # function __dash {
    # ....
    # if [ $var == "{language}" ] ; then prefix="dash://"$var: ; fi // replace {language}

Open Dash preferences > Docsets. There you will find the name of the need to register you. 



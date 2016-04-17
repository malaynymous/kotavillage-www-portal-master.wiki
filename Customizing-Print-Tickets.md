In the current nighlies, there is the ability to customise the printed tickets with CSS and HTML. The menu item is Ticket Print Settings.

Example by malaynymous
https://avatars3.githubusercontent.com/u/18498242?v=3&u=16bc05c81bd73a28c7b7d413a0d762043ce4d8bb&s=140

Pre HTML

(The IP addresses/urls here should be replaced with ones that point to the correct locations)
<center><img src="https://scontent-kul1-1.xx.fbcdn.net/hphotos-xfp1/v/t1.0-9/13000068_10209305300168639_2415688689271864417_n.jpg?oh=4be81d0ab0e1f848dcef8f9a07d01463&oe=57ACF04D" width="210" height="60"/></center>

<bottom><img src="https://www.whitehatsec.com/wp-content/themes/whitehat/images/whs-logo.png" witdh="7" height="16" align="right"/></bottom

Post Ticket HTML
<bottom><img src="https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcQDx32Y-gziuZrBjk2JCabOedehCciL5SznNrfrvtaKwHQ-pqd7uA" witdh="90" height="55" align="bottom"/></bottom>

CSS

body {
    line-height: 1.5;
    color: dimgrey;
    background-color : khaki;
    font-family: "Helvetica Neue", Arial, Helvetica, sans-serif;
    padding: 0;
    margin: 0;
}

.cutout_ticket {
    outline: solid 1px darkkhaki;
    margin: 0.1cm;
    width: 5.5cm;
    float: left;
    text-align: left;
    font-size: 10pt;
    page-break-inside: avoid;
}

.ticket_item_label {
    padding-left: 0.3em;
    width: 5.5em;
    display: inline-block;
}

.info_username, .info_password {
    font-weight: bold;
}
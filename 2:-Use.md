**Command name :**<br>
`g810-led`<br>
`g410-led`<br>
`g610-led`<br>
`g910-led`<br>

**Use :**<br>
`-s  effect :                  Set keyboard startup effect`<br>
<br>
`-a  color :                   Set all keys`<br>
`-g  group, color :            Set a group of keys`<br>
`-k  key, color :              Set a key`

`-an  color :                  Set all keys without commit`<br>
`-gn  group, color :           Set a group of keys without commit`<br>
`-kn  key, color :             Set a key without commit`

`-c :                          Commit changes`

`-fx-color color :             Set static color effect`<br>
`-fx-breathing color, speed :  Set breathing effect`<br>
`-fx-cycle speed :             Set color cycle effect`<br>
`-fx-hwave speed :             Set horizontal color wave effect`<br>
`-fx-vwave speed :             Set vertical color wave effect`<br>
`-fx-cwave speed :             Set center color wave effect`<br>

`-p  porfilefile :             Load a profile`

`-h | --help :                 This help message`<br>
`-lk | --list-keys :           List keys in groups`

`color formats :                 RRGGBB (hex value for red, green and blue)`<br>
`speed formats :                 SS (hex value for speed)`<br>

`effect values :                 rainbow, color`<br>
`key values :                    abc... 123... and other`<br>
`group values :                  logo, indicators, fkeys, modifiers, multimedia, arrows, numeric, functions, keys, gkeys`<br>

**samples :**<br>
`g810-led -p /etc/g810/profile # Set a profile`<br>
`g810-led -k logo ff0000 # Set color of a key`<br>
`g810-led -a 00ff00 # Set color of all keys`<br>
`g810-led -g fkeys ff00ff # Set color of a group of keys`<br>
`g810-led -s color # Set keyboard power on effect`<br>
`g810-led -fx-color 00ff00 # Set fixed color effect`<br>
`g810-led -fx-breathing 00ff00 0a # Set breathing effect`<br>
`g810-led -fx-cycle 0a # Set color cycle effect`<br>
`g810-led -fx-hwave 0a # Set horizontal wave effect`<br>
`g810-led -fx-vwave 0a # Set vertical wave effect`<br>
`g810-led -fx-cwave 0a # Set center wave effect`<br>

**Samples with no commit :**<br>
`g810-led -an 000000 # Set color of all key with no action`<br>
`g810-led -gn modifiers ff0000 # Set color of a group with no action`<br>
`g810-led -kn w ff0000 # Set color of a key with no action`<br>
`g810-led -kn a ff0000 # Set color of a key with no action`<br>
`g810-led -kn s ff0000 # Set color of a key with no action`<br>
`g810-led -kn d ff0000 # Set color of a key with no action`<br>
`g810-led -c # Commit all changes`<br>

**G610 :**<br>
`g610-led -a 60 # Set intensity of all keys`<br>
`g610-led -k logo ff # Set intensity of a key`<br>
`g610-led -g fkeys aa # Set intensity of a group of keys`<br>
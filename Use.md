**Use :**<br>
-s  effect :          Set keyboard startup effect<br>
<br>
-a  color :           Set all keys<br>
-g  group, color :    Set a group of keys<br>
-k  key, color :      Set a key

-an color :           Set all keys without commit<br>
-gn group, color :    Set a group of keys without commit<br>
-kn key, color :      Set a key without commit

-c :                  Commit changes

-p  porfilefile :     Load a profile

-h | --help :         this help message

color formats :         RRGGBB (hex value for red, green and blue)

effect values :         rainbow, color<br>
key values :            abc... 123... and other<br>
group values :          logo, indicators, fkeys, modifiers, multimedia, arrows, numeric, functions, keys<br>
                        raw0, raw1, raw2, raw3, raw4, raw5, raw6

**sample :**<br>
sudo g810-led -k logo ff0000<br>
sudo g810-led -a 00ff00<br>
sudo g810-led -g fkeys ff00ff<br>
sudo g810-led -s color<br>

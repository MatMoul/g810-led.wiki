**Usages :**
* -s  effect :          Set keyboard startup effect
* 
* -a  color :           Set all keys
* -g  group, color :    Set a group of keys
* -k  key, color :      Set a key
*
* -an color :           Set all keys without commit
* -gn group, color :    Set a group of keys without commit
* -kn key, color :      Set a key without commit
*
* -c :                  Commit changes
*
* -p  porfilefile :     Load a profile
*
*  -h | --help :         this help message
*
* color formats :         RRGGBB (hex value for red, green and blue)
*
* effect values :         rainbow, color
* key values :            abc... 123... and other
* group values :          logo, indicators, fkeys, modifiers, multimedia, arrows, numeric, functions, keys
*                         raw0, raw1, raw2, raw3, raw4, raw5, raw6

**sample :**
* g810-led -k logo ff0000
* g810-led -a 00ff00
* g810-led -g fkeys ff00ff
* g810-led -s color

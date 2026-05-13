Some querks of the coding style

# adjust_path.py
I use this module to change my path because of the way source is laid out on my machines.  It normally will have no effect on you.  Feel free to empty the file if you do not like its contents

# if __name__ == "__main__": usage
At the top of most files.  In development running of most file will result in the whole app being run by means of main.py

# lots of white space, equal sign and other code column alignment
I find it more readable, may or may not blacken in future.

# cast instance variable to locals
-- I need to explain....

# parenthesis around strings
Often used when not necessary because makes extension of string to multi-line string easy.

# unnecessary local variables

as in
<pre>
msg       = ( "some message" )
print( msg )
</pre>
Why:
* can assist in debug
* helps keep lines short
* may be more readable
* if local is used multiple times actually speeds code ( does no slow down )
* typos are caught in locals but not instance var.



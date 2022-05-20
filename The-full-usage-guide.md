# Here is the basic usage

Well, thanks for putting my script into work and see how fast your servers' passwords can be cracked! Oh wait, this feature (automatically try to connect to server) will be added soon!

Alright, here is how to use BruteCrack!

`python3 brutecrack.py min_length:max_length:output_file`

`min_length` specifies the minimum length of the generated passwords. `max_length` should pretty much explain itself... `output_file` will determine which file is chosen to store the generated passwords in. **The chosen file will then be overwritten without any warnings, at least as of Version 2.0.**

# Advanced... NO, EVERYONE SHOULD KNOW THESE THINGS

By default and for the convinience of my testing, the password will only contain characters from these letters: a, b, c and d. (yep, you heard it right) But luckily for you, this can be modified easily by changing the `char_list` variable inside of the script. But then, you have to really type every character the password can/should contain. Lowercase and uppercase have to be typed seperately.

# Porting the crack() function to other scripts (read this first, and then the update below)

Basically, crack() is the **core component**, no joke, of BruteCrack. Here is its definition and function string.

`crack(length, charlist, password, op_file)`

`length specifies how long the password should be, `
`charlist specifies which characters are allowed, `
`and password is used for temp. password storage, `
`just pass through an !empty! list to it,`
`op_file specifies the output file`
	
`Advanced usage for the password parameter: You can theoretically`
`add a beginning of the to-be-cracked passwords by modifying this`
`list, since crack() will append the to-be-cracked password and not`
`overwrite existing content. However, this hasn't been tested and`
`I honestly don't know if this function can be painlessly ported`
`to other scripts.`

I tried to keep the crack() function as portable as possible. The only thing now is the fact that you have to pass through an empty list in the third argument when calling from __main__. But that's not a huge problem for now, I assume. 
The second small problem is that crack() will directly write to a file instead of returning the list of all generated passwords so your RAM is kept at relatively low usage. I mean, come on, 1tb RAM might not be enough if you saved everything into it. But that introduces the problem: The file variable has to be pre-defined and opened in __main__. 
Sorry, but I can't let your RAM go vroom broom and I don't have the skill to find a more perfect solution beside of writing to a file directly. If you want to keep your __main__ as clean as possible anyways, use another function like the below one which calls crack() and keeps things nice and clean:

`def call_crack():`
    `with open("your_file.txt", "w") as file:`
        `crack(your_length, your_char_list, list(), file)`

# Modifying what crack() should do / Porting crack() to other scripts

I updated the crack() function so it can do much more than just writing to a file. Compare the old and the new definition of crack():

Old: `crack(length, charlist, password, op_file)`
New: `crack(length, charlist, password, function)`

The op_file has been replaced by function. Nothing changes for you if you don't want to change the default behavior of writing to a file because I also covered that, but if you do want to modify the standard behavior, it's very simple. Just modify your function in such a way so it only takes a password as its argument:

`yourfunction(password)`

Now that you have the power, you can do anything you want :)

# End

Let me know in issues if anything was stated incorrectly in this or other wiki pages/READMEs/usage files! Add the label `text-related` to your issue!
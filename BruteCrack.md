Welcome to the BruteCrack wiki!

BruteCrack is designed to be a simple and extremely lightweight tool for listing (features might be add later) passwords into a file using the old good Brute Force algorithm. The user specifies the minimum length, the maximum length of the password and the output filename.

## Usage

`python3 <brutecrack_filename> min_length:max_length:output_file_name`

The usage is very simple. Nothing really complicated here. The only thing you should pay attention to is the `output_file_name` because the selected file **will be overwritten without warnings**! Be sure to backup the original file or pick a free filename.

After executing the command, the file specified by `output_file_name` should contain all possible passwords in the criteria specified.

## Well, what does CL mean?

You've probably found it in the code files. Kinda weird abbreviation, right? For me, it stands for command line. So CLI would mean command line arguments.
Nah, there are people who simply write the full word. But that's not the lazy me.
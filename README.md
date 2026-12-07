# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
mkdir my-folder

<img width="411" height="39" alt="image" src="https://github.com/user-attachments/assets/f257f26b-2f11-4ba4-96d4-fe101f2098a2" />



Remove the directory "my-folder"

## COMMAND AND OUTPUT
rmdir my-folder
<img width="490" height="104" alt="image" src="https://github.com/user-attachments/assets/a6457ee0-03d0-4292-914d-5091c62a7a2f" />


Create the file Rose.txt

## COMMAND AND OUTPUT

COPY CON Rose.txt
A clock in a office can never get stolen
Too many employees watch it all the time


<img width="815" height="497" alt="image" src="https://github.com/user-attachments/assets/a511bac9-b185-4dfe-b003-0a79d768950e" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT

echo “hello world” > hello.txt
type hello.txt
<img width="498" height="158" alt="image" src="https://github.com/user-attachments/assets/72e1cc34-068e-4dc2-a1b7-e7c7d8219039" />


Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
copy hello.txt hello1.txt
type hello1.txt

<img width="528" height="136" alt="image" src="https://github.com/user-attachments/assets/a114b3f7-efed-4538-bce9-aa3fcefebe5b" />



Remove the file hello1.txt

## COMMAND AND OUTPUT
del hello1.txt
dir hello1.txt

<img width="461" height="238" alt="image" src="https://github.com/user-attachments/assets/ebeb4c47-f602-4ce7-90a5-74b3219f23b4" />


List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
assoc | more
<img width="551" height="839" alt="image" src="https://github.com/user-attachments/assets/35deb6e7-0381-4001-892a-1bb44a493716" />

List out all the associated file extensions 

## COMMAND AND OUTPUT
fc hello.txt Rose.txt
<img width="557" height="246" alt="image" src="https://github.com/user-attachments/assets/47c0086d-fba5-43b6-b64c-b428f9c059e6" />



Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".


@echo off
set name=John
echo Hello, %name%!
pause



## OUTPUT
<img width="601" height="246" alt="image" src="https://github.com/user-attachments/assets/1bc9bdbb-07db-43ca-a7d3-48c73cfca1f2" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT

<img width="409" height="168" alt="image" src="https://github.com/user-attachments/assets/523107b7-70ac-4600-9cec-c7b0aa918258" />


Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT

<img width="631" height="241" alt="image" src="https://github.com/user-attachments/assets/b83134d9-028c-4690-9a8d-40f9b24d5f46" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT
<img width="496" height="415" alt="image" src="https://github.com/user-attachments/assets/68b52f1e-62c9-4581-8c77-a337cc59269b" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.




# RESULT:
The commands/batch files are executed successfully.


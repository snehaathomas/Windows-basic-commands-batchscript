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

<img width="712" height="264" alt="image" src="https://github.com/user-attachments/assets/51583b02-3aa8-4c3b-b6b5-23cedb1743be" />



Remove the directory "my-folder"


## COMMAND AND OUTPUT

<img width="730" height="307" alt="image" src="https://github.com/user-attachments/assets/ceec3be6-0c0c-4259-a0b7-aade5119125b" />



Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="737" height="300" alt="image" src="https://github.com/user-attachments/assets/a08020f6-32c5-4e4f-9195-960cb0bfa39c" />



Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT

<img width="704" height="74" alt="image" src="https://github.com/user-attachments/assets/dfc61f8a-c836-4967-9c03-6a7aed4ea95d" />



Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT

<img width="715" height="102" alt="image" src="https://github.com/user-attachments/assets/053c4ecd-8953-429d-81d6-36b9a5771e48" />



Remove the file hello1.txt

## COMMAND AND OUTPUT

<img width="720" height="201" alt="image" src="https://github.com/user-attachments/assets/2803a392-1df5-4af6-8d16-b3f51c7251bb" />



List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT

<img width="699" height="624" alt="image" src="https://github.com/user-attachments/assets/65ee7ad7-e136-4174-b021-486b31b8d882" />



List out all the associated file extensions 

## COMMAND AND OUTPUT

<img width="661" height="576" alt="image" src="https://github.com/user-attachments/assets/e25b9d9c-f9af-43b1-8322-124cdd035810" />



Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

<img width="696" height="144" alt="image" src="https://github.com/user-attachments/assets/dac477e6-3117-4dc6-8b54-ef18b3c2a5bd" />


## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".



## OUTPUT

<img width="713" height="90" alt="image" src="https://github.com/user-attachments/assets/62587ca5-244e-46e2-9a80-d91d5565d31d" />




Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

## OUTPUT

<img width="713" height="238" alt="image" src="https://github.com/user-attachments/assets/b2d5ddf7-bad4-41b3-9ef1-d71f1db94170" />




Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.


## OUTPUT

<img width="708" height="186" alt="image" src="https://github.com/user-attachments/assets/c3ffb78f-8452-483c-bec2-004a64b3b636" />




Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT

<img width="709" height="96" alt="image" src="https://github.com/user-attachments/assets/d29f3076-4b9e-4d02-af8d-284cd06e830e" />



Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

<img width="696" height="416" alt="image" src="https://github.com/user-attachments/assets/ba82ab40-467b-42f7-a2fc-8db2f664d781" />


# RESULT:
The commands/batch files are executed successfully.


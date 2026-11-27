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

## COMMAND AND OUTPUT
```
cat > Rose.txt
```
A clock in an office can never get stolen
Too many employees watch it all the time
<img width="618" height="162" alt="Screenshot 2026-11-27 095836" src="https://github.com/user-attachments/assets/01c210cf-e18b-4e7a-a237-fc8f18fc7ecd" />

## COMMAND AND OUTPUT
ls
<img width="841" height="441" alt="Screenshot 2026-11-27 095849" src="https://github.com/user-attachments/assets/e8d835ba-0417-4db2-ad5c-d123b6629d3c" />

## COMMAND AND OUTPUT
```
cp Rose.txt Rose1.txt
cat Rose1.txt
mv Rose1.txt NewRose.txt
rm NewRose.txt
```
<img width="602" height="142" alt="image" src="https://github.com/user-attachments/assets/b698083b-172e-4788-9af7-24208e3cfdff" />

## COMMAND AND OUTPUT
ls

<img width="830" height="446" alt="image" src="https://github.com/user-attachments/assets/36697ced-3758-444f-97d0-87357c4d66d3" />


## COMMAND AND OUTPUT
rm NewRose.txt

<img width="747" height="102" alt="image" src="https://github.com/user-attachments/assets/f8ddd297-8179-4586-93a3-bb55e45b0286" />



## Exercise 2: Advanced Batch Scripting
```
name="John"
echo "Hello, $name!"
```
## OUTPUT
<img width="932" height="182" alt="image" src="https://github.com/user-attachments/assets/99c62342-cbf0-4adc-b8fa-e3d780dc2f79" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

```
#!/bin/bash

while true
do
    read -p "Enter a number: " number

    if [ $((number % 2)) -eq 1 ]
    then
        echo "$number is an odd number."
    else
        echo "$number is an even number."
    fi

    read -p "Do you want to check another number? (Y/N): " choice

    if [[ "$choice" == "N" || "$choice" == "n" ]]
    then
        break
    fi
done

echo "Thank you!"
```

## OUTPUT

<img width="1096" height="456" alt="image" src="https://github.com/user-attachments/assets/9e58bd38-31d9-4ab3-8f09-8b2eb3d3952f" />


```
#!/bin/bash

for i in 1 2 3 4 5
do
    echo "Number: $i"
done
```

## OUTPUT
<img width="622" height="182" alt="Screenshot 2026-11-27 095939" src="https://github.com/user-attachments/assets/f284839c-c10a-4963-bdc9-6fd70454db8f" />




Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

```

if [ -f sample.txt ]
then
    echo "sample.txt exists."
else
    echo "sample.txt does not exist."
fi
```
## OUTPUT

<img width="492" height="172" alt="image" src="https://github.com/user-attachments/assets/f3288aaa-6374-4c3f-90d0-1c53a3db7b65" />

Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.
```
#!/bin/bash

while true
do
    echo "1. Say Hello"
    echo "2. Create a File"
    echo "3. Exit"

    read -p "Choose an option: " choice

    case $choice in
        1)
            echo "Hello, World!"
            ;;
        2)
            echo "Creating a file..."
            echo "This is a new file" > newfile.txt
            ;;
        3)
            echo "Goodbye!"
            break
            ;;
        *)
            echo "Invalid choice"
            ;;
    esac
done
```
## OUTPUT

<img width="747" height="451" alt="Screenshot 2026-11-27 095950" src="https://github.com/user-attachments/assets/9a4d7227-ff71-41c3-92f1-ce0fadf82546" />


# RESULT:
The commands/batch files are executed successfully.


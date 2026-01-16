# Bash tutorial

1.  Basic Script Structure:
    Create a new file with a .sh extension, for example, myscript.sh. Open it with a text editor (like nano, vim, or gedit).

    -   Comment

        ```bash
        #!/bin/bash

        # This is a comment

        echo "Hello, World!"
        ```

    -   Make it executable:

        ```bash
        #!/bin/bash
        chmod +x myscript.sh
        ```

    -   Run the script:

        ```bash
          #!/bin/bash
          ./myscript.sh
        ```

2.  Variables:

    ```bash
      #!/bin/bash
      name="John"
      echo "Hello, $name!"
    ```

3.  Input from User:

    ```bash
        #!/bin/bash
        echo "Enter your name:"
        read name
        echo "Hello, $name!"
    ```

4.  Conditionals:

    ```bash
      #!/bin/bash
      echo "Enter your age:"
      read age
      if [ $age -ge 18 ]; then
        echo "You are an adult."
      else
        echo "You are a minor."
      fi
    ```

5.  Loops:

    -   For Loop:

        ```bash
        #!/bin/bash
        for i in {1..5}; do
          echo "Iteration $i"
        done
        ```

    -   While Loop:

        ```bash
          #!/bin/bash
          counter=1
          while [ $counter -le 5 ]; do
            echo "Iteration $counter"
            ((counter++))
          done
        ```

6.  Functions:

    ```bash
    #!/bin/bash
    greet() {
      echo "Hello, $1!"
    }
    greet "Alice"
    greet "Bob"
    ```

7.  Command-Line Arguments:

    ```bash
    #!/bin/bash
    echo "Script name: $0"
    echo "First argument: $1"
    echo "Second argument: $2"
    ```

8.  File Operations:

    ```bash
    #!/bin/bash
    filename="example.txt"

    # Check if file exists

    if [ -e $filename ]; then
    echo "$filename exists."
    else
      echo "$filename does not exist."
    fi

    # Read file line by line

    while IFS= read -r line; do
    echo "Line: $line"
    done < "$filename"
    ```

9.  Exit Status:
    Every command in Bash returns an exit status, typically 0 for success and non-zero for failure. You can use this in scripts.

    ```bash
    #!/bin/bash
    ls /nonexistent-directory
    if [ $? -ne 0 ]; then
    echo "Error: Directory not found."
    fi
    ```

11. Arrays:
    ```bash
    #!/bin/bash
    fruits=("Apple" "Orange" "Banana")
      echo "First fruit: ${fruits[0]}"
      echo "All fruits: ${fruits[@]}"
    ```
12. String Manipulation:
    ```bash
    #!/bin/bash
    text="Hello, World!"
    echo "Length of text: ${#text}"
    echo "Substring: ${text:0:5}"
    ```
13. Case Statements:

    ```bash
    #!/bin/bash
    echo "Enter a fruit:"
    read fruit

    case $fruit in
      "Apple")
        echo "Selected fruit is Apple."
      ;;
      "Orange" | "Mango")
        echo "Selected fruit is Orange or Mango."
      ;;
      \*)
        echo "Unknown fruit."
      ;;
    esac

    ```

14. Math Operations:
    ```bash
    #!/bin/bash
    num1=10
    num2=5
    sum=$((num1 + num2))
    echo "Sum: $sum"
    ```
15. File Permissions:
    ```bash
    #!/bin/bash
    filename="example.txt"
    chmod +x $filename # Make the file executable
    ```
16. Environment Variables:
    ```bash
    #!/bin/bash
    echo "Home directory: $HOME"
    echo "User: $USER"
    ```
17. Redirecting Output:
    ```bash
    #!/bin/bash
    echo "This is a message" > output.txt
    echo "This is another message" >> output.txt # Append to the file
    ```
18. Pipelines:

    ```bash
    #!/bin/bash
    echo "List of files in /bin:"
    ls /bin | grep "sh"
    ```

19. Functions with Return Values:

    ```bash
    #!/bin/bash
    add() {
    result=$(( $1 + $2 ))
      return $result
    }

    add 3 5
    echo "Sum: $?"
    ```

20. Reading from a File:
    ```bash
    #!/bin/bash
    while IFS= read -r line; do
      echo "Line: $line"
    done < input.txt
    ```
21. Checking if a Command Exists:

    ```bash
    #!/bin/bash
    command="ls"
    if command -v $command &> /dev/null; then
      echo "$command exists."
    else
      echo "$command does not exist."
    fi
    ```

21. Making Scripts Portable:
        Use `#!/usr/bin/env` bash as the shebang line instead of `#!/bin/bash`. This helps in making the script more portable.

22. Error Handling:
    Use the trap command to handle errors or signals gracefully.

    ```bash
    #!/bin/bash
    trap 'echo "Error occurred"; exit 1' ERR
    ```

23. Creating Temporary Files:

    ```bash
    #!/bin/bash
    tempfile=$(mktemp)
    echo "This is temporary" > $tempfile

    # Use $tempfile...

    rm $tempfile
    ```

24. Debugging:
    Add `set -x` at the beginning of the script to enable debugging. It prints each command and its arguments to the standard error output.

25. User Confirmation:
    ```bash
    #!/bin/bash
    read -p "Do you want to continue? (y/n): " answer
    if [ "$answer" == "y" ]; then
      echo "Continuing..."
    else
      echo "Exiting..."
    exit 1
    fi
    ```
26. Prompting for Password:
    ```bash
    #!/bin/bash
    echo -n "Enter your password: "
    read -s password
    echo "Password entered."
    ```
27. Running Commands in the Background:
    ```bash
    #!/bin/bash
    command &
    ```
28. Getting Current Date and Time:
    ```bash
    #!/bin/bash
    current_date=$(date +"%Y-%m-%d")
    echo "Current date: $current_date"
    ```
29. Checking if a Directory Exists:
    ```bash
    #!/bin/bash
    directory="mydir"
    if [ -d $directory ]; then
      echo "$directory exists."
    else
      echo "$directory does not exist."
    fi
    ```
30. Sleeping:

    ```bash
    #!/bin/bash
    echo "Sleeping for 3 seconds..."
    sleep 3
    echo "Awake!"
    ```

31. Checking if a File is Empty:
    ```bash
    #!/bin/bash
    file="example.txt"
    if [ -s $file ]; then
      echo "$file is not empty."
    else
      echo "$file is empty."
    fi
    ```
32. Using Wildcards (Globbing):
    ```bash
    #!/bin/bash
    for file in \*.txt; do
      echo "Processing $file"
    done
    ```
33. Checking if a String is Empty:
    ```bash
    #!/bin/bash
    str=""
    if [ -z "$str" ]; then
      echo "String is empty."
    else
      echo "String is not empty."
    fi
    ```
34. Reading Passwords Securely:
    ```bash
    #!/bin/bash
    echo -n "Enter your password: "
    read -s password
    echo -e "\nPassword entered."
    ```
35. Getting Process IDs:
    ```bash
    #!/bin/bash
    process_name="myprocess"
    pid=$(pgrep $process_name)
    echo "Process ID of $process_name: $pid"
    ```
36. Using getopts for Command-Line Options:

    ```bash
    #!/bin/bash
    while getopts ":a:b:" opt; do
      case $opt in
        a)
          arg_a="$OPTARG"
          ;;
        b)
          arg_b="$OPTARG"
          ;;
        \?)
          echo "Invalid option: -$OPTARG" >&2
          exit 1
          ;;
        :)
          echo "Option -$OPTARG requires an argument." >&2
          exit 1
          ;;
      esac
    done

    echo "Option a: $arg_a"
    echo "Option b: $arg_b"

    ```

37. Creating a Menu:

    ```bash
    #!/bin/bash
    PS3="Select an option: "
    options=("Option 1" "Option 2" "Quit")
    select opt in "${options[@]}"; do
    case $opt in
      "Option 1")
        echo "You chose Option 1."
        ;;
      "Option 2")
        echo "You chose Option 2."
        ;;
      "Quit")
        break
        ;;
      *) echo "Invalid option";;
    esac
    done
    ```

38. Appending to an Array:
    ```bash
    #!/bin/bash
    fruits=("Apple" "Orange")
    fruits+=("Banana")
      echo "All fruits: ${fruits[@]}"
    ```
39. Checking Network Connectivity:
    ```bash
    #!/bin/bash
    ping -c 1 google.com &> /dev/null
    if [ $? -eq 0 ]; then
      echo "Internet is reachable."
    else
      echo "Internet is not reachable."
    fi
    ```
40. Checking if a Command is Running:
    ```bash
    #!/bin/bash
    process_name="myprocess"
    if pgrep -x $process_name > /dev/null; then
      echo "$process\*name is running."
    else
      echo "$process_name is not running."
    fi
    ```
41. Colorizing Output:
    ```bash
    #!/bin/bash
    RED='\033[0;31m'
    NC='\033[0m' # No Color
    echo -e "${RED}This is in red.${NC}"
    ```
42. Getting External Input Safely:
    ```bash
    #!/bin/bash
    read -p "Enter a value: " -r input
    echo "You entered: $input"
    ```
43. Checking if a Command Succeeded:
    ```bash
    #!/bin/bash
    mkdir mydirectory && echo "Directory created successfully."
    ```
44. Using awk for Text Processing:
    ```bash
    #!/bin/bash
    echo "John 25" | awk '{print "Name: " $1; print "Age: " $2}'
    ```
45. Finding and Replacing in Files:
    ```bash
    #!/bin/bash
    sed -i 's/old/new/g' myfile.txt
    ```
46. Displaying Disk Usage:
    ```bash
    #!/bin/bash
    df -h
    ```
47. Checking Uptime:
    ```bash
    #!/bin/bash
    uptime
    ```
48. Running Commands Asynchronously:
    ```bash
    #!/bin/bash
    command1 &
    command2 &
    wait
    echo "Both commands have finished."
    ```
49. Appending Date to File Names:
    ```bash
    #!/bin/bash
    current_date=$(date +"%Y%m%d")
    mv myfile.txt myfile*$current_date.txt
    ```
50. Checking if a Variable is Set:
    ```bash
    #!/bin/bash
    if [ -z ${myvar+x} ]; then
      echo "myvar is not set."
    else
      echo "myvar is set to $myvar."
    fi
    ```

## Advanced Bash Tutorial

51. Strict Mode (Safer Scripts):
    ```bash
    #!/bin/bash
    set -euo pipefail
    IFS=$'\n\t'
    ```

52. Using Arrays with Indices and Associative Arrays:
    ```bash
    #!/bin/bash
    declare -a nums=(10 20 30)
    echo "Index 1: ${nums[1]}"

    declare -A colors=([apple]=red [banana]=yellow)
    echo "Apple color: ${colors[apple]}"
    ```

53. Here-Documents and Here-Strings:
    ```bash
    #!/bin/bash
    cat <<'EOF' > config.txt
    key=value
    path=/var/app
    EOF

    read -r line <<< "single line input"
    echo "$line"
    ```

54. Robust Filename Handling (Null Delimited):
    ```bash
    #!/bin/bash
    find . -type f -print0 | while IFS= read -r -d '' file; do
      echo "Found: $file"
    done
    ```

55. Safer Temporary Directories:
    ```bash
    #!/bin/bash
    tmpdir=$(mktemp -d)
    trap 'rm -rf "$tmpdir"' EXIT
    echo "Working in $tmpdir"
    ```

56. Parallel Execution with xargs:
    ```bash
    #!/bin/bash
    printf '%s\n' *.log | xargs -n 1 -P 4 gzip
    ```

57. Command Substitution vs. Process Substitution:
    ```bash
    #!/bin/bash
    count=$(wc -l < file.txt)
    diff <(sort file_a.txt) <(sort file_b.txt)
    ```

58. Checking Exit Codes in Pipelines:
    ```bash
    #!/bin/bash
    set -o pipefail
    false | true
    echo "Pipeline exit code: $?"
    ```

59. Functions with Local Variables:
    ```bash
    #!/bin/bash
    greet() {
      local name="$1"
      echo "Hello, $name"
    }
    greet "Sam"
    ```

60. Signal Handling (Cleanup on Interrupt):
    ```bash
    #!/bin/bash
    cleanup() {
      echo "Cleaning up..."
    }
    trap cleanup INT TERM
    sleep 30
    ```

61. Using coprocess for Async Tasks:
    ```bash
    #!/bin/bash
    coproc worker { while read -r line; do echo "Got: $line"; done; }
    echo "Hello" >&"${worker[1]}"
    read -r reply <&"${worker[0]}"
    echo "$reply"
    ```

62. Formatting Output with printf:
    ```bash
    #!/bin/bash
    printf "Name: %-10s Age: %02d\n" "Alice" 7
    ```

63. JSON Parsing with jq:
    ```bash
    #!/bin/bash
    echo '{"name":"Alex","role":"dev"}' | jq -r '.name'
    ```

64. Safer Globbing with shopt:
    ```bash
    #!/bin/bash
    shopt -s nullglob
    for file in *.csv; do
      echo "CSV: $file"
    done
    ```

65. Readonly Variables and Functions:
    ```bash
    #!/bin/bash
    readonly api_url="https://example.com"
    readonly -f my_function
    ```

66. Using getopts with Long Options (Manual Parsing):
    ```bash
    #!/bin/bash
    while [[ $# -gt 0 ]]; do
      case "$1" in
        --env=*)
          env="${1#*=}"
          ;;
        --env)
          env="$2"
          shift
          ;;
        *)
          echo "Unknown option: $1" >&2
          exit 1
          ;;
      esac
      shift
    done
    echo "Environment: $env"
    ```

67. Using timeout to Limit Command Runtime:
    ```bash
    #!/bin/bash
    timeout 5s long_running_command
    ```

68. Debugging with PS4:
    ```bash
    #!/bin/bash
    PS4='+ ${BASH_SOURCE}:${LINENO}:${FUNCNAME[0]}: '
    set -x
    echo "Debugging output"
    ```

69. Creating Named Pipes (FIFOs):
    ```bash
    #!/bin/bash
    mkfifo mypipe
    echo "data" > mypipe &
    cat < mypipe
    rm mypipe
    ```

70. Profiling a Script with time:
    ```bash
    #!/bin/bash
    time ./myscript.sh
    ```

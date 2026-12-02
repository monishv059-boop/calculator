# Ex.No:06 JavaScript Calculator
## Date:
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
~~~

<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        .calc {
            display: flex;
            justify-content: center;
            margin: 15px;
        }

        .calc input {
            width: 40px;
            height: 40px;
            background-color: red;
            color: white;
            text-align: center;
            margin: 5px;
            border: none;
            cursor: pointer;
        }

        h1 {
            text-align: center;
        }

        #cal {
            display: block;
            margin: 0 auto 20px auto;
            width: 190px;
            height: 60px;
            font-size: 18px;
            text-align: right;
            padding-right: 10px;
            background-color: blue;
            color: red;
        }

        .container {
            width: 220px;
            margin: 0 auto;
            padding: 20px;
            background-color: white;
            border: 3px solid black;
            border-radius: 12px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
        }

        .calc input:hover {
            background-color: blue;
            color: white;
        }

        body {
            display: flex;
            justify-content: center;
            flex-direction: column;
            align-items: center;
            height: 100vh;
            background-color: white;
        }
    </style>
</head>

<body>

    <h1>Simple Calculator</h1>

    <div class="container">

        <input type="text" id="cal">

        <div class="calc">
            <input type="button" value="1" onclick="cal.value+='1'">
            <input type="button" value="2" onclick="cal.value+='2'">
            <input type="button" value="3" onclick="cal.value+='3'">
            <input type="button" value="+" onclick="cal.value+='+'">
        </div>

        <div class="calc">
            <input type="button" value="4" onclick="cal.value+='4'">
            <input type="button" value="5" onclick="cal.value+='5'">
            <input type="button" value="6" onclick="cal.value+='6'">
            <input type="button" value="-" onclick="cal.value+='-'">
        </div>

        <div class="calc">
            <input type="button" value="7" onclick="cal.value+='7'">
            <input type="button" value="8" onclick="cal.value+='8'">
            <input type="button" value="9" onclick="cal.value+='9'">
            <input type="button" value="*" onclick="cal.value+='*'">
        </div>

        <div class="calc">
            <input type="button" value="0" onclick="cal.value+='0'">
            <input type="button" value="C" onclick="cal.value=''">
            <input type="button" value="=" onclick="cal.value=eval(cal.value)">
            <input type="button" value="/" onclick="cal.value+='/'">
        </div>

    </div>

</body>
</html>

~~~



## OUTPUT
![alt text](<web 6.1-1.png>)
![alt text](<ewb 6.2-1.png>)
## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.



# student-registration-in-HTML-


<!DOCTYPE html>
<html>
<head>
    
    <title>Student Registration Form</title>

    <style>
        button {
            color: black;
        }
        label{
            color: black;
        }
       button[type="submit"] {
        background-color: green;
       }
       button[type="reset"] {
        background-color: red;
       }
    </style>
</head>
<body>
    <hr>
    <h1 align="center">Student Registration Form</h1>
<form>
    <fieldset>
        Name:
        <input type="text"placeholder="Enter Your Name">
        <br><br>

        EMAIL:
        <input type="text"placeholder="Enter Your Email">
        <br><br>
        Password:
        <input type="password"placeholder="Enter your Password">
        <br><br>
        AGE:
        <input type="number"placeholder="Enter your age">
        <br><br>
        Gender:
        <input type="radio"Name="Gender">Male
        <input type="radio"Name="Gender">Female
        <br><br>
        <label>Country:</label>
       
        <select name="country" id="country">
            <option value="">Select Country</option value>
            <option value="India">India</option value>
            <option value="Russia">Russia</option value>
            <option value="Columbia">Columbia</option value>
            <option value="USA">USA</option value>
            <option value="Yours Daddy's Land">Yours Daddy's Land</option>
        </select>
        <br><br>
        <b>ADDRESS:</b>
        <input type="text" placeholder="Enter Your Address">
        <br><br>
        Attach Document:
        <br>
        <input class="document-input" type="file" name="document">
        <br><br>
        <button type="submit">Done</button>
        <button type="reset">Clear</button>

        <input type="image" src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR13uvGfcnec5WqYQgJukd9dTXH0uiUAKsidEU16e1_Hw&s=10"width="50px" height="5p"></button>

    </fieldset>
</form>
</body>
</html>
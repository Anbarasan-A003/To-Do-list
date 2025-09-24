<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>To-Do List</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f6f9;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }
        .container {
            background: #fff;
            padding: 20px 30px;
            border-radius: 12px;
            box-shadow: 0px 4px 10px rgba(0,0,0,0.1);
            width: 350px;
        }
        h2 {
            text-align: center;
            color: #333;
        }
        #input {
            width: 70%;
            padding: 8px;
            border: 1px solid #ccc;
            border-radius: 6px;
            outline: none;
        }
        button {
            padding: 8px 12px;
            margin-left: 5px;
            background: #007bff;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }
        button:hover {
            background: #0056b3;
        }
        ul {
            margin-top: 15px;
            padding: 0;
            list-style: none;
        }
        li {
            background: #f9f9f9;
            margin-bottom: 8px;
            padding: 10px;
            border-radius: 6px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border: 1px solid #ddd;
        }
        li button {
            background: #dc3545;
            padding: 5px 10px;
        }
        li button:hover {
            background: #a71d2a;
        }
    </style>
</head>
<body>
    <div class="container">
        <h2>To-Do List</h2>
        <input id="input">
        <button onclick="add()">Add</button>
        <ul id="listcontainer">
            <li>Hello
                <button onclick="deleteitem(event)">Delete</button>
            </li>
        </ul>
    </div>

    <script>
        var ul = document.getElementById("listcontainer");
        var input = document.getElementById("input");

        function add() {
            if(input.value.trim() === "") return;
            var listitem = document.createElement("li");
            listitem.innerHTML = input.value + " <button onclick='deleteitem(event)'>Delete</button>";
            ul.append(listitem);
            input.value = "";
        }

        function deleteitem(event) {
        event.target.parentElement.remove();
        }
    </script>
</body>
</html>

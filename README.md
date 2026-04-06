<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Expense Tracker</title>
<style>
    body {
        font-family: Arial;
        background: #f4f4f4;
        text-align: center;
    }
    .container {
        background: white;
        padding: 20px;
        margin: 40px auto;
        width: 300px;
        box-shadow: 0 0 10px gray;
        border-radius: 10px;
    }
    input, button {
        margin: 10px;
        padding: 10px;
        width: 80%;
    }
    button {
        background: green;
        color: white;
        border: none;
        cursor: pointer;
    }
    ul {
        list-style: none;
        padding: 0;
    }
    li {
        background: #eee;
        margin: 5px;
        padding: 8px;
        display: flex;
        justify-content: space-between;
    }
</style>
</head>

<body>

<div class="container">
    <h2>Expense Tracker</h2>

    <input type="text" id="desc" placeholder="Description">
    <input type="number" id="amount" placeholder="Amount">

    <button onclick="addExpense()">Add Expense</button>

    <h3>Total: ₹<span id="total">0</span></h3>

    <ul id="list"></ul>
</div>

<script>
let total = 0;

function addExpense() {
    let desc = document.getElementById("desc").value;
    let amount = document.getElementById("amount").value;

    if (desc === "" || amount === "") {
        alert("Please enter details");
        return;
    }

    amount = Number(amount);
    total += amount;

    document.getElementById("total").innerText = total;

    let li = document.createElement("li");
    li.innerHTML = `${desc} - ₹${amount} 
        <button onclick="removeExpense(this, ${amount})">X</button>`;

    document.getElementById("list").appendChild(li);

    document.getElementById("desc").value = "";
    document.getElementById("amount").value = "";
}

function removeExpense(button, amount) {
    total -= amount;
    document.getElementById("total").innerText = total;
    button.parentElement.remove();
}
</script>

</body>
</html>

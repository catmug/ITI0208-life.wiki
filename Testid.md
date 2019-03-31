Funktsionaalsed
1. Kasutaja saab sisse logida
2. Kasutaja saab registreerida ennast süsteemi kasutajaks
3. Kasutaja saab expensi sisestada
4. Kasutaja saab expensi muuta
5. Kasutaja saab kategooriat lisada
6. Kasutaja saab kategooriat muuta

Mittefunktsionaalsed
1. Kasutaja saab tagasiside kui ta on kursoriga nupu kohal
2. Kasutaja saab tagasiside kui ta sisestab expensi
3. Kas on ilus
4. Kas expense'i sisestamine on mugav
5. Kas layout on loogilise ülesehitusega/vastab headele tavadele

Testjuhtum:

<table><tr><td>Test Scenario ID</td><td>Login-supertest-1</td><td></td><td></td></tr><tr><td>Test Case Description</td><td>Login</td><td>Test Priority</td><td>High</td></tr><tr><td>Pre-Requisite</td><td>A valid user account</td><td>Post-Requisite</td><td>NA</td></tr></table>
<table><tr><th>S.No</th><th>Action</th><th>Inputs</th><th>Expected Output</th><th>Actual Output</th><th>Test Browser</th><th>Test Result</th><th>Test Comments</th></tr><tr><td>1</td><td>Open website</td><td>localhost:9000</td><td>Expense tracker home</td><td>Expense tracker home</td><td>Chrome vX</td><td>Pass</td><td></td></tr><tr><td>2</td><td>enter correct name and password</td><td>u.name:<br>tõnu<br>p.word:<br>tõukemaasikas</td><td>Login succsess.<br>Navigated to frontpage</td><td>Login succsess.<br>Doesen't go to frontpage</td><td></td><td>Fail</td><td>not finished</td></tr></table>

<table><tr><td>Test Scenario ID</td><td>Register-supertest-1</td><td></td><td></td></tr><tr><td>Test Case Description</td><td>Register user</td><td>Test Priority</td><td>High</td></tr><tr><td>Pre-Requisite</td><td>NA</td><td>Post-Requisite</td><td>NA</td></tr></table>
<table><tr><th>S.No</th><th>Action</th><th>Inputs</th><th>Expected Output</th><th>Actual Output</th><th>Test Browser</th><th>Test Result</th><th>Test Comments</th></tr><tr><td>1</td><td>Open website</td><td>localhost:9000</td><td>Expense tracker home</td><td>Expense tracker home</td><td>Chrome vX</td><td>Pass</td><td></td></tr><tr><td>2</td><td>Go to registration page</td><td>click registration link</td><td>registration page opens</td><td>registration page opens</td><td></td><td>pass</td><td></td></tr><tr><td>3</td><td>enter name and password</td><td>u.name:<br>new_user123<br>p.word:<br>testpass</td><td>Registration succsess.<br>Navigated to frontpage</td><td>Registration succsess.<br>Doesen't go to frontpage</td><td></td><td>Fail</td><td>not finished</td></tr></table>

--
<table>
    <tr>
        <td>Test Scenario ID</td>
        <td>Register-supertest-1</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Test Case Description</td>
        <td>Add Expense</td>
        <td>Test Priority</td>
        <td>High</td>
    </tr>
    <tr>
        <td>Pre-Requisite</td>
        <td>NA</td>
        <td>Post-Requisite</td>
        <td>NA</td>
    </tr>
</table>
<table>
    <tr>
        <th>S.No</th>
        <th>Action</th>
        <th>Inputs</th>
        <th>Expected Output</th>
        <th>Actual Output</th>
        <th>Test Browser</th>
        <th>Test Result</th>
        <th>Test Comments</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Open website</td>
        <td>localhost:9000</td>
        <td>Expense tracker home</td>
        <td>Expense tracker home</td>
        <td> Firefox Quantum v66</td>
        <td>Pass</td>
        <td></td>
    </tr>
    <tr>
        <td>2</td>
        <td>Go to registration page</td>
        <td>click registration link</td>
        <td>registration page opens</td>
        <td>registration page opens</td>
        <td></td>
        <td>pass</td>
        <td></td>
    </tr>
    <tr>
        <td>3</td>
        <td>enter name and password</td>
        <td>u.name:<br>test<br>p.word:<br>test</td>
        <td>Registration succsess.<br>Navigated to login page</td>
        <td>Registration succsess.<br>Navigated to login page</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
    <tr>
        <td>4</td>
        <td>Log in with the created user</td>
        <td>u.name:<br>test<br>p.word:<br>test</td>
        <td>Login succsess.<br>Navigated to main app view</td>
        <td>Login succsess.<br>Not navigated to main view</td>
        <td></td>
        <td>Fail</td>
        <td>Takes 2 clicks to redirect</td>
    </tr>
    <tr>
		<td>5</td>
		<td>Go to settings tab </td>
		<td>Click settings tab</td>
		<td>Settings tab opens</td>
		<td>Settings tab opens</td>
		<td></td>
		<td>Pass</td>
		<td></td>
	</tr>
    <tr>
        <td>6</td>
        <td>Insert expense amount</td>
        <td>Amount: as 10</td>
        <td>10</td>
        <td>10</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
	<tr>
        <td>7</td>
        <td>Insert comment</td>
        <td>Comment: fries</td>
        <td>fries</td>
        <td>fries</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
	<tr>
        <td>8</td>
        <td>Choose category</td>
        <td>Category: Food</td>
        <td>Food</td>
        <td>Food</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
	<tr>
        <td>9</td>
        <td>Click "save" button</td>
        <td>Category: Food</td>
        <td>some feedback</td>
        <td>nothing</td>
        <td></td>
        <td>Pass</td>
        <td>feedback needs to be added</td>
    </tr>
</table>
--
<table>
    <tr>
        <td>Test Scenario ID</td>
        <td>Edit-expense-supertest-1</td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td>Test Case Description</td>
        <td>Edit expense</td>
        <td>Test Priority</td>
        <td>High</td>
    </tr>
    <tr>
        <td>Pre-Requisite</td>
        <td>At least one saved expense to edit</td>
        <td>Post-Requisite</td>
        <td>NA</td>
    </tr>
</table>
<table>
    <tr>
        <th>S.No</th>
        <th>Action</th>
        <th>Inputs</th>
        <th>Expected Output</th>
        <th>Actual Output</th>
        <th>Test Browser</th>
        <th>Test Result</th>
        <th>Test Comments</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Open website</td>
        <td>localhost:9000</td>
        <td>Expense tracker home</td>
        <td>Expense tracker home</td>
        <td> Firefox Quantum v66</td>
        <td>Pass</td>
        <td></td>
    </tr>
    <tr>
        <td>2</td>
        <td>Go to registration page</td>
        <td>click registration link</td>
        <td>registration page opens</td>
        <td>registration page opens</td>
        <td></td>
        <td>pass</td>
        <td></td>
    </tr>
    <tr>
        <td>3</td>
        <td>Enter name and password</td>
        <td>u.name:<br>test<br>p.word:<br>test</td>
        <td>Registration succsess.<br>Navigated to login page</td>
        <td>Registration succsess.<br>Navigated to login page</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
    <tr>
        <td>4</td>
        <td>Log in with the created user</td>
        <td>u.name:<br>test<br>p.word:<br>test</td>
        <td>Login success.<br>Navigated to main app view</td>
        <td>Login success.<br>Not navigated to main view</td>
        <td></td>
        <td>Fail</td>
        <td>Takes 2 clicks to redirect</td>
    </tr>
    <tr>
		<td>5</td>
		<td>Go to "view expenses" tab </td>
		<td>Click button "view expenses"</td>
		<td>View expenses tab opens</td>
		<td>View expenses tab opens</td>
		<td></td>
		<td>Pass</td>
		<td></td>
	</tr>
    <tr>
        <td>6</td>
        <td>Go to edit modal</td>
        <td>Click "edit" button</td>
        <td>Edit modal opens</td>
        <td>Edit modal opens</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
	<tr>
        <td>7</td>
        <td>Change amount</td>
        <td>Amount: 2000</td>
        <td>2000</td>
        <td>2000</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
	<tr>
        <td>8</td>
        <td>Change comment</td>
        <td>Comment: New comment</td>
        <td>New comment</td>
        <td>New comment</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
	<tr>
        <td>9</td>
        <td>Change category</td>
        <td>Click "choose category" and choose "Electronics"</td>
        <td>Electronics</td>
        <td>Electronics</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
	<tr>
        <td>10</td>
        <td>Save the changes</td>
        <td>Click "save" button</td>
        <td>some feedback</td>
        <td>NA</td>
        <td></td>
        <td>Pass</td>
        <td>some kind of feedback would be nice</td>
    </tr>
	<tr>
        <td>11</td>
        <td>Exit modal view</td>
        <td>Click "x" button at the top right corner</td>
        <td>Closes modal view</td>
        <td>Closes modal view</td>
        <td></td>
        <td>Pass</td>
        <td></td>
    </tr>
</table>

<table><tr><td>Test Scenario ID</td><td>Add-category-supertest-1</td><td></td><td></td></tr><tr><td>Test Case Description</td><td>Add Category</td><td>Test Priority</td><td>High</td></tr><tr><td>Pre-Requisite</td><td>NA</td><td>Post-Requisite</td> <td>NA</td></tr></table><table><tr><th>S.No</th><th>Action</th><th>Inputs</th><th>Expected Output</th><th>Actual Output</th><th>Test Browser</th><th>Test Result</th><th>Test Comments</th></tr><tr><td>1</td><td>Open website</td><td>localhost:9000</td><td>Expense tracker home</td><td>Expense tracker home</td><td> Firefox Quantum v66</td><td>Pass</td><td></td></tr><tr><td>2</td><td>Go to registration page</td><td>click registration link</td><td>registration page opens</td><td>registration page opens</td><td></td><td>pass</td><td></td></tr><tr><td>3</td><td>enter name and password</td><td>u.name:<br>test<br>p.word:<br>test</td><td>Registration succsess.<br>Navigated to login page</td><td>Registration succsess.<br>Navigated to login page</td><td></td><td>Pass</td><td></td></tr><tr><td>4</td><td>Log in with the created user</td><td>u.name:<br>test<br>p.word:<br>test</td> <td>Login succsess.<br>Navigated to main app view</td><td>Login succsess.<br>Not navigated to main view</td><td></td><td>Fail</td><td>Takes 2 clicks to redirect</td></tr><tr><td>5</td><td>Go to add Category tab </td><td>click add category tab</td><td>Add category tab opens</td><td>add category tab opens</td><td></td><td>Pass</td><td></td></tr><tr><td>6</td><td>Input category name</td><td>name:<br>chilli</td><td>The category is added</td><td>The category is added</td><td></td><td>Pass</td><td></td></tr></table>

<table><tr><td>Test Scenario ID</td><td>Rename-category-supertest-1</td><td></td><td></td></tr><tr><td>Test Case Description</td><td>Rename Category</td><td>Test Priority</td><td>High</td></tr><tr><td>Pre-Requisite</td><td>NA</td><td>Post-Requisite</td> <td>NA</td></tr></table><table><tr><th>S.No</th><th>Action</th><th>Inputs</th><th>Expected Output</th><th>Actual Output</th><th>Test Browser</th><th>Test Result</th><th>Test Comments</th></tr><tr><td>1</td><td>Open website</td><td>localhost:9000</td><td>Expense tracker home</td><td>Expense tracker home</td><td> Firefox Quantum v66</td><td>Pass</td><td></td></tr><tr><td>2</td><td>Go to registration page</td><td>click registration link</td><td>registration page opens</td><td>registration page opens</td><td></td><td>pass</td><td></td></tr><tr><td>3</td><td>enter name and password</td><td>u.name:<br>test<br>p.word:<br>test</td><td>Registration succsess.<br>Navigated to login page</td><td>Registration succsess.<br>Navigated to login page</td><td></td><td>Pass</td><td></td></tr><tr><td>4</td><td>Log in with the created user</td><td>u.name:<br>test<br>p.word:<br>test</td> <td>Login succsess.<br>Navigated to main app view</td><td>Login succsess.<br>Not navigated to main view</td><td></td><td>Fail</td><td>Takes 2 clicks to redirect</td></tr><tr><td>5</td><td>Go to settings tab </td><td>Click settings tab</td><td>Settings tab opens</td><td>Settings tab opens</td><td></td><td>Pass</td><td></td></tr><tr><td>6</td><td>choose category to change<br>and new name</td><td>Choose "Riided" from dropdown<br>input "fashion" as new name</td><td>Category renamed</td><td>Category renamed</td><td></td><td>Pass</td><td></td></tr></table>

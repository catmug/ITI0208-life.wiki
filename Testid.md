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


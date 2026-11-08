# ResMarket

A marketplace app for university residence students, built in C# WinForms with
SQL Server. It started as Applications Development coursework at Walter Sisulu
University and grew past the brief: accounts, password recovery, messaging
between students, and photos on listings.

![login screen](login-ui.png)

## What it does

- Sign up, log in, change password, recover a forgotten one
- Post items for sale with a photo, edit and delete listings
- Browse what other students are selling and open a listing's details
- Message a seller, with a messages screen per account
- Profile page with your own details and listings

![dashboard](dashboard%20ui.png)

## Stack

C# / .NET Framework WinForms, SQL Server via `SqlConnection` with parameterised
queries, Visual Studio. Listing images are stored as file paths on disk.

## Running it

Open `resMarket/resMarket.sln` in Visual Studio and run. The forms currently
point at `Server=LILLY\SQLEXPRESS;Database=resMarketDB` — change the connection
string in the forms to your own SQL Server instance before running. The database
holds users, listings and messages.

## Honest limitations

This was built and tested on one machine against local SQL Server. The
connection string is hard-coded in the forms (a coursework shortcut I would
move to config now), passwords are compared as stored rather than hashed, and
there are no automated tests. Those three are the first things I'd fix in a
next version; the queries are parameterised at least, so input never lands in
SQL text.
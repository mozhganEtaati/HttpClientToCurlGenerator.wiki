# HttpClientToCurl

**HttpClientToCurl** is an extension in **.NET** that helps you easily view everything set in your `HttpClient` or `HttpRequestMessage` as an equivalent **cURL** command.

---

## 🔍 What it does

- Converts your `HttpClient` or `HttpRequestMessage` request into a **curl script**.
- Lets you **verify** whether the generated data is correct before sending it to an external service or Provider.
- If you encounter an error, you can **run the curl script**, inspect the output, and quickly identify and fix the problem.

---

## 🚀 Why it’s useful
- When working with APIs in .NET, one of the most common challenges is debugging requests. We often want to see exactly what gets sent - headers, body, query strings, everything. This package makes debugging HTTP requests **simpler and faster**.
- Helps you **create or update Postman collections** when you don’t already have one for the external service or Provider you’re working with.
- Saves time compared to manually reproducing requests in Postman or other tools.

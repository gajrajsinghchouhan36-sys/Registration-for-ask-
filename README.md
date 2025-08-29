# Registration-for-ask-
Registration form koi bhi sawal puchho 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Registration Form</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .form-container {
      background: white;
      padding: 25px;
      border-radius: 15px;
      box-shadow: 0px 4px 10px rgba(0,0,0,0.2);
      width: 350px;
    }
    .form-container h2 {
      text-align: center;
      margin-bottom: 20px;
    }
    label {
      font-weight: bold;
      display: block;
      margin: 10px 0 5px;
    }
    input, textarea {
      width: 100%;
      padding: 8px;
      margin-bottom: 15px;
      border-radius: 8px;
      border: 1px solid #ccc;
      outline: none;
    }
    button {
      width: 100%;
      padding: 10px;
      background: #007BFF;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      cursor: pointer;
    }
    button:hover {
      background: #0056b3;
    }
  </style>
</head>
<body>
  <div class="form-container">
    <h2>Registration Form</h2>
    <form action="https://formsubmit.co/gajrajsinghchouhan36@gmaol.com" method="POST">
      <!-- Security settings -->
      <input type="hidden" name="_captcha" value="false">
      <input type="hidden" name="_next" value="https://thankyoupage.com">

      <label for="name">नाम:</label>
      <input type="text" id="name" name="Name" placeholder="अपना नाम लिखें" required>

      <label for="desc">Text Description:</label>
      <textarea id="desc" name="Description" rows="4" placeholder="कुछ भी लिखें..." required></textarea>

      <label for="datetime">Date & Time:</label>
      <input type="datetime-local" id="datetime" name="DateTime" required>

      <button type="submit">Submit</button>
    </form>
  </div>
</body>
</html>

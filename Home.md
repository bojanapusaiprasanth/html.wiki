<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Registration Form</title>
</head>
<body>
  <h1 style="text-align: center;">Registration Form</h1>
  <form action="mailto:saiprasanth981@gmail.com" method="post" enctype="text/plain" name="Email form">
    <table>
      <tr>
        <th>
          <label for="name" style="text-align: start;"">Name:</label>
        </th>
        <td>
          <input type="text" placeholder="Upper case letters only" name="name" id="name" spellcheck="true" size="24" minlength="10" maxlength="23" required> 
        </td>
      </tr>
      <tr>
        <th>
          <label for="telNO" style="text-align: center;"">Phone Number:</label>
        </th>
        <td>
          <input type="tel" placeholder="xxx-xxx-xxxx" id="telNO" name="telNO" pattern="[0-9]{3}-[0-9]{3}-[0-9]{4}" size="23" required maxlength="13" minlength="10">
        </td>
      </tr>
      <tr>
        <th>
          <label for="emailid">Email Id:</label>
        </th>
        <td>
          <input type="email" id="emailid" name="emailid" pattern=".+@gmail\.com" size="30" placeholder="example@mail.com" required>
        </td>
      </tr>
      <tr>
        <th>
          <label for="pass">Password:</label>
        </th>
        <td>
          <input type="password" name="pass" id="pass" placeholder="Password" minlength="8" maxlength="30" required>
        </td>
      </tr>
      <tr>
        <th>
          <label for="gender">Gender:</label>
        </th>
        <td>
          <input type="radio" name="gender" id="gender">Male
          <input type="radio" name="gender" id="gender">Female
        </td>
      </tr>
      <tr>
        <th>
          <label for="dob">Date of Birth:</label>
        </th>
        <td>
          <input type="date" name="dob" id="dob">
        </td>
      </tr>
      <tr>
        <th>
          <label for="hobbies">Hobbies:</label>
        </th>
        <td>
          <input type="checkbox" name="hobbies" id="sing" value="sing">
          <label for="sing">Sing</label>
          <input type="checkbox" name="hobbies" id="dance" value="dance">
          <label for="dance">Dance</label>
          <input type="checkbox" name="hobbies" id="fight" value="fight">
          <label for="fight">Fight</label>
        </td>
      </tr>
      <tr>
        <th>
          <label for="edu">Education Qualification:</label>
        </th>
        <td>
          <input list="eddetails" id="edu" name="eddetails" />
          <datalist id="eddetails">
            <option value="10+2">
            <option value="Graduate">
            <option value="PostGraduate">
            <option value="Phd">
            <option value="Highschool">
            <option value="PrivateJob">
          </datalist>
        </td>
      </tr>
      <tr>
        <th>
          <label for="address">Address:</label>
        </th>
        <td>
          <textarea name="address" id="address" cols="25" rows="5" placeholder="Please Enter your Address"></textarea>
        </td>
      </tr>
      <tr>
        <th>
          <input type="submit" value="Submit" style="text-align: center;">
          <input type="reset" value="Reset" style="text-align: center;">
        </th>
      </tr>
    </table>
  </form>
</body>
</html>

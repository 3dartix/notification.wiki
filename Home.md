# Real estate price notification and collection of current offers. 

### Main functional: 
* Monitoring of several major real estate portals;
* Parse ads and add to database;
* Other additional features;
* Quick search new ads;
* Notifications;
* Search for duplicate ads and sort by a good price.

### Database schema:

<table>
   <caption>Таблица размеров обуви</caption>
   <tr>
    <th>name entity</th>
    <th>Fields</th>
    <th>Description</th>
   </tr>
   <tr>
     <td>country</td>
     <td>Id <br>name <br>list[region]</td>
     <td>Country</td>
   </tr>
   <tr>
     <td>region</td>
     <td>Id <br>country <br>list[city]</td>
     <td>Region of country.</td>
   </tr>
   <tr>
     <td>city</td>
     <td>Id <br>name <br>country <br>region <br>list [area] </td>
     <td>Region of country.</td>
   </tr>
   <tr>
     <td>district</td>
     <td>id <br>name <br>city <br>list [street] </td>
     <td>Region of country.</td>
   </tr>
  </table>
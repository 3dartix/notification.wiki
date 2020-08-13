# Real estate price notification and collection of current offers. 

### Main functional: 
* Monitoring of several major real estate portals;
* Parse ads and add to database;
* Other additional features;
* Quick search new ads;
* Notifications;
* Search for duplicate ads and sort by a good price.

### Project Schema:
![project schema](https://github.com/3dartix/notification/blob/master/pic/scheme.jpg)

### Database description:

<table>
   
   <tr>
    <th width ="10%">name entity</th>
    <th width ="10%">Fields</th>
    <th width ="30%" >Description</th>
   </tr>
   <tr>
     <td >country</td>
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
     <td>Id <br>name <br>country <br>region <br>list[area] </td>
     <td>City should always have a country but not always have a region, in this case you should to use pre-created an empty region.</td>
   </tr>
   <tr>
     <td>district</td>
     <td>id <br>name <br>city <br>list[street] </td>
     <td>District of city.</td>
   </tr>
   <tr>
     <td>street</td>
     <td>id <br>name <br>district <br>list[group ad] <br>list[ad] </td>
     <td>In list[object] will be contains ads with the same address.<br>In list[ad] will be contains ads with a unique address.</td>
   </tr>
  </table>

#### Because fields of address entities cannot be null it must be filled with pre-created empty objects.

<table>
   <tr>
    <th width ="10%">name entity</th>
    <th width ="10%">Fields</th>
    <th width ="30%">Description</th>
   </tr>
   <tr>
     <td>Address</td>
     <td>Id <br>country <br>region <br>city <br>district <br>street</td>
     <td>unifying class</td>
   </tr>
  </table>

<table>
   <tr>
    <th width ="10%">name entity</th>
    <th width ="10%">Fields</th>
    <th width ="30%">Description</th>
   </tr>
   <tr>
     <td width ="30%">Group ad</td>
     <td>Id <br>Address <br>District <br>List[ad]</td>
     <td>if there are many proposals in one building, they will be in one group.</td>
   </tr>
   <tr>
     <td>Ad</td>
     <td>Id <br>Address <br>Quantity room <br>Quadrature <br>Lease period <br>Price <br>Details price <br>Title <br>Description <br>Link to resource </td>
     <td>Publication date – when the ad was added to database. <br>Obsolete ad and not found again must be removed </td>
   </tr>
</table>

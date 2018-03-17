I had the wrong approach the first time I coded this app. I started by creating an object to store table rows and td's. Then I read off that object and used append to insert td's into tr's and tr's into the table.

I think what I should have done was created a long string and inserted that using pixelCanvass.innerHTML = myHtmlString. I think that might be faster. 

-- grab the height and width from the form
-- create a tableHtml holder
-- loop through the each tr 
----within each tr loop through each td and add them to tableHtml

let tableHtml = "";
for(var i=0; i<height.length; i++){
  tableHtml += "\<tr\>";
  for(var j=0; j<width.length; j++){
    if(j===width.length-1){
      tableHtml += "\<td\>\<\/td\>\<\/tr\>"
    } else {
      tableHtml += "\<td\>\<\/td\>";
    }
  }
}

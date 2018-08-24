### lmsCliAdd  
____  

<dl>
  <dt>lmsCliAdd</dt>
    <dd>Add input parameter name and (optional) value.</dd>
</dl>  

____  

**Description**  

    lmsCliAdd pName pValue  

<ul>
  Add input parameter name and (optional) value.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>pName</dt>
      <dd>parameter name</dd>
    <dt>pValue</dt>
      <dd>(optional) parameter value</dd>
  </dl>
</ul>  

____  

**Returns**  

<ul>
  <dl>
    <dt>lmsResult</dt>
      <dd>0 = no errors<br>
          non-zero = error code</dd>
  </dl>
</ul>  

____  

**Example(s)**  

    lmsCliAdd "name" "mary"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsCliAdd failed ($errorCode)."
        exit $errorCode
     }


The script above will add the index "name" with the value "mary" to the input parameter table.  

____  


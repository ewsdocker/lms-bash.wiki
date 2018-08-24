### lmsCliCheck  
____  

<dl>
  <dt>lmsCliCheck</dt>
    <dd>If the parameter name is valid, store the value in the parameter table.</dd>
</dl>  

____  

**Description**  

    lmsCliCheck pName pValue  

<ul>
  If the parameter name is valid, store the value in the parameter table.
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

    lmsCliCheck "name" "mary"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsCliCheck failed ($errorCode)."
        exit $errorCode
     }


The script above will set the parameter index "name" to the value "mary" if the input parameter name is valid.  

____  


### lmsClinName  
____  

<dl>
  <dt>lmsClinName</dt>
    <dd>Return the current element name from the cli command parameter name and value.</dd>
</dl>  

____  

**Description**  

    lmsClinName command cmndNum name

<ul>
  Return the current element name from the cli command parameter name and value.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>command</dt>
      <dd>the cli command (parameter name)</dd>
    <dt>cmndNum</dt>
      <dd>command stack level (index)</dd>
    <dt>name</dt>
      <dd>location to store the element name</dd>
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

    lmsClinName "name" "mary"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsClinName failed ($errorCode)."
        exit $errorCode
     }


The script above will add the index "name" with the value "mary" to the input parameter table.  

____  


### lmsClinNext  
____  

<dl>
  <dt>lmsClinNext</dt>
    <dd>Advance to the next parameter.</dd>
</dl>  

____  

**Description**  

    lmsClinNext nodeName  

<ul>
  Advance to the next parameter.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>nodeName</dt>
      <dd>the name of the table to iterate</dd>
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

    lmsClinNext "cliParameters"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsClinNext failed ($errorCode)."
        exit $errorCode
     }


The script above will move the iterator of the node table _cliParameters_ to the next element in the table.  It will exit with error code if the end of the table is being exceeded.

____  


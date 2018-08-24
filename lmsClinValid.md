### lmsClinValid  
____  

<dl>
  <dt>lmsClinValid</dt>
    <dd>Check the validity of the current parameter iterator.</dd>
</dl>  

____  

**Description**  

    lmsClinValid node valid  

<ul>
  Check the validity of the current parameter iterator.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>node</dt>
      <dd>the name of the cli command to create</dd>
    <dt>valid</dt>
      <dd>location to store the result</dd>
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

    declare result=0
    
    lmsClinValid "load" result
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsClinValid failed ($errorCode)."
        exit $errorCode
     }


The script above will return the validity of the current iterator for the "load" parameter.  

____  


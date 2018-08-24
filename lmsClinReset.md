### lmsClinReset  
____  

<dl>
  <dt>lmsClinReset</dt>
    <dd>Reset the iterator to the first parameter.</dd>
</dl>  

____  

**Description**  

    lmsClinReset nodeName  

<ul>
  Reset the iterator to the first parameter.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>nodeName</dt>
      <dd>The name of the cli command to create.</dd>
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

    lmsClinReset "load"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsClinReset failed ($errorCode)."
        exit $errorCode
     }


The script above will reset the iterator for the indicated parameter.  

____  


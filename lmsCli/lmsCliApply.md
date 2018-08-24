### lmsCliApply  
____  

<dl>
  <dt>lmsCliApply</dt>
    <dd>Apply the pending input parameters.</dd>
</dl>  

____  

**Description**  

    lmsCliApply  

<ul>
  Apply the pending input parameters.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>None</dt>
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

    lmsCliApply
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsCliApply failed ($errorCode)."
        exit $errorCode
     }


The script above will apply the pending input parameters to the designated global variables.  

____  


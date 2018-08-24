### lmsCliParse  
____  

<dl>
  <dt>lmsCliParse</dt>
    <dd>Parse the cli global buffer array into cli parameter tables.</dd>
</dl>  

____  

**Description**  

    lmsCliParse  

<ul>
  Parse the cli global buffer array into cli parameter tables.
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

    lmsCliParse
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsCliParse failed ($errorCode)."
        exit $errorCode
     }


The script above will parse the current command-line-input buffer into the cli parameter table.  

____  


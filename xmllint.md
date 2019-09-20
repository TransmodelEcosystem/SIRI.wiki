To harmonize the XML, XSD and WSDL-files they should always be treated with xmllint before integrating them.
`
    $env:XMLLINT_INDENT = " "
    get-childitem "C:\Users\ue71603\MG_Daten\Siri\2.0r" -recurse | where {$_.extension -eq ".xsd"} | % {
    C:\Users\ue71603\MG_Tools\xmllint\bin\xmllint.exe --format  $_.FullName --output $_.FullName
    }
    get-childitem "C:\Users\ue71603\MG_Daten\Siri\2.0r" -recurse | where {$_.extension -eq ".xml"} | % {
        C:\Users\ue71603\MG_Tools\xmllint\bin\xmllint.exe --format  $_.FullName --output $_.FullName
    }
    get-childitem "C:\Users\ue71603\MG_Daten\Siri\2.0r" -recurse | where {$_.extension -eq ".wsdl"} | % {
         C:\Users\ue71603\MG_Tools\xmllint\bin\xmllint.exe --format  $_.FullName --output $_.FullName
    }`
# Example in PowerShell


# Example in Linux
`find . -name "*xsd" -type f | while read i; do XMLLINT_INDENT=" " 
xmllint --pretty 1 "$i" > "$i.pretty"; mv "$i.pretty" "$i"; done find . -name "*xml" -type f | while read i; do > XMLLINT_INDENT=" " 
xmllint --pretty 1 "$i" > "$i.pretty"; mv "$i.pretty" "$i"; done find . -name "*wsdl" -type f | while read i; do XMLLINT_INDENT=" " xmllint --pretty 1 "$i" > "$i.pretty"; mv "$i.pretty" "$i"; done
`

# XMLLint
* Usage: http://xmlsoft.org/xmllint.html
* Download: http://xmlsoft.org/downloads.html
* Installation: https://stackoverflow.com/questions/19546854/installing-xmllint

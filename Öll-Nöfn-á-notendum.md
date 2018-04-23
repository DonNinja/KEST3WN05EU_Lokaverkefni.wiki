$notendur = Import-Csv .\lokaverk_notendur.csv

 foreach ($n in $notendur) {
    $NameLength = $n.Nafn.Length
    
    $Name = $n.Nafn.Split(" ") |Select-Object -First 5
    
    $Name
    
    $FName = $n.Nafn.Split(" ") | Select-Object -First ($Name.Count - 1)
    
    $fylki = @()
    $fylki += $FName
    if ($fylki.Length -ge 2){
        $FName = $fylki[0]
        $fylki = $fylki | Where-Object { $_ –ne $fylki[0] }
        $Mname = $fylki
    }    
    
    $Lname = $n.Nafn.Split(" ") | Select-Object -Last 1

    $Lname
}

$Name
$FName
$Mname
$Lname
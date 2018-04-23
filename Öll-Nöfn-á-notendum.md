$notendur = Import-Csv .\lokaverk_notendur.csv

$notendanofnNem = @()

 foreach ($n in $notendur) {

    $tala = 1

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

    if ($n.Hlutverk -eq "Nemendur") {

        $notendanafnNem = ($FName[0] + $FName[1] + $Lname[0] + $Lname[1] + $tala).ToLower()

        if ($notendanafnNem -in $notendanofnNem){

            $tala += 1

            $notendanafnNem = ($FName[0] + $FName[1] + $Lname[0] + $Lname[1] + $tala).ToLower()
        }
        $notendanofnNem += $notendanafnNem

    }

}
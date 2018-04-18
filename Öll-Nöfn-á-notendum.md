$notendur = Import-Csv .\lokaverk_notendur.csv

foreach($n in $notendur){

    $NameLength = $n.Nafn.Length

    $Name = $n.Nafn.Split(" ") |Select-Object -First 5

    $FName = $n.Nafn.Split(" ") | Select-Object -First ($Name.Count - 1)

    $FName

    $Lname = $n.Nafn.Split(" ") | Select-Object -Last 1

    $Lname

}
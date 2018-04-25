$notendur = Import-Csv .\lokaverk_notendur.csv

foreach($n in $notendur) {
        $Name = $n.Nafn.Split(" ") | Select-Object -First 5;
        $FNames = $n.Nafn.Split(" ") | Select-Object -First ($Name.Count - 1);
        $FName = $n.Nafn.Split(" ") | Select-Object -First 1;
        $LName = $n.Nafn.Split(" ") | Select-Object -Last 1;
        $NafnFylki = @();
        $samname = "";
        $NafnFylki += $Fname;
        $NafnFylki += " ";
        $NafnFylki += $Lname;
        foreach($a in $NafnFylki) {

            if($n.Hlutverk -eq "Kennarar"){
                $a = $a.ToLower()
                $a = $a -replace 'á','a'
                $a = $a -replace 'ú','u'
                $a = $a -replace 'ð','d'
                $a = $a -replace 'í','i'
                $a = $a -replace 'ó','o'
                $a = $a -replace 'ú','u'
                $a = $a -replace 'þ','th'
                $a = $a -replace 'æ','ae'
                $a = $a -replace 'ö','o'
                $a = $a -replace 'ý','y'
                $a = $a -replace 'é','e'
                $a = $a -replace ' ','.'

                $samname += $a
            }
            if($n.Hlutverk -eq "Nemendur") {

                $isnafn = ""

                foreach ($k in $NafnFylki) {
                    $k = $k -replace 'á','a'
                    $k = $k -replace 'ú','u'
                    $k = $k -replace 'ð','d'
                    $k = $k -replace 'í','i'
                    $k = $k -replace 'ó','o'
                    $k = $k -replace 'ú','u'
                    $k = $k -replace 'þ','th'
                    $k = $k -replace 'æ','ae'
                    $k = $k -replace 'ö','o'
                    $k = $k -replace 'ý','y'
                    $k = $k -replace 'é','e'

                    $isnafn += $k
                }

                $FNameen = $isnafn.Split(" ") | Select-Object -First 1

                $FNameis = $n.Nafn.Split(" ") | Select-Object -First ($Name.Count - 1)

                $Lnameis = $n.Nafn.Split(" ") | Select-Object -Last 1

                $Lnameen = $isnafn.Split(" ") | Select-Object -Last 1
            }
        }
                 if ($n.Hlutverk -eq "Nemendur") {
                    $notendanafnNem = ($FNameen[0] + $FNameen[1] + $Lnameen[0] + $Lnameen[1] + $tala).ToLower()
                    if ($notendanafnNem -in $samname){
                        $tala += 1
                        $notendanafnNem = ($FNameen[0] + $FNameen[1] + $Lnameen[0] + $Lnameen[1] + $tala).ToLower()
                    }
                    $samname += $notendanafnNem
                }
            
            $samname
        }


https://pastebin.com/52Wq5NYu
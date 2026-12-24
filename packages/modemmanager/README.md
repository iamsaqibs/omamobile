# modemmanager

Arch's ModemManager with five fixes for Qualcomm phones; the PKGBUILD header
says what each one is for. `0001` is ours and not upstream yet: with two SIM
cards on standby, ModemManager makes the card in logical slot 1 primary.

GPS needs two steps before the modem's location engine starts. Registering as
its master client is LuCiLuna/oneplus9pro-arch's patch, fetched at build time.
`0002` (ours, not upstream) then lifts the engine lock that Android keeps in the
modem while its location setting is off; without it the engine reports "engine
locked". The lock is lifted only when something asks for GPS.

Checked on a OnePlus 9 Pro with two cards: one stable modem object, and NMEA
with satellites in view indoors. Not checked: a position fix under open sky,
eSIM, one card in the second slot only, mobile data, switching the primary
slot.

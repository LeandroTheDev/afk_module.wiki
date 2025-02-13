- Soft AFK: minimal afk player just standing still relaxing probably or just leave rapidly from the computer
- Full AFK: a player that is afk for too long
#

- millisecondsPerModule => every this amount of seconds the system will make their checks for afk players
#
- enableModuleMoviment => enables the afk check for moviments (player standing still for too long)
- softAfkThresholdMoviment => how much ticks of moviment module to say that he is a soft afk player
- fullAfkThresholdMoviment => how much ticks of moviment module to say that he is a full afk player
- lastDistanceToCountAsThresholdMoviment => this is the distance between ticks to be considered a non afk player
#
- enableModuleCamera => enables the afk check for camera moviments (player not moving his camera, supports third person too)
- softAfkThresholdMoviment => how much ticks of camera module to say that he is a soft afk player
- fullAfkThresholdMoviment => how much ticks of camera module to say that he is a full afk player
- lastYawDistanceToCountAsThresholdCamera => this is the horizontal distance between ticks to be considered a non afk player
- lastPitchDistanceToCountAsThresholdCamera => this is the vertical distance between ticks to be considered a non afk player
#
- kickWhenFullAfk => kick players when detected is full afk
- kickMessageToPlayerKicked => the message to show in disconnect dialog for the player
- enableExtendedLog => debugging porpuses
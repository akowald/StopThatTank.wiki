## Do TFBots work in Stop that Tank!?

Yes, STT has support for TFBots. On offensive they will escort the cart and deliver the Bomb during the Bomb Deploy mini-round. On defense they will attack the Tank and defend against the Bomb. There's even support to prevent giving TFBots troublesome Giant Robot weapons they don't have the logic to use correctly. They can still get stuck if they can't fit through parts of the map as a giant. You can edit the .nav file and block off certain pathways so bots don't take them.

## How can I add STT support for pre-existing custom maps?

For the most part, STT will work automatically on any Payload or Payload Race map. 

However, the Tank may get stuck in tight areas, or fall through "dynamic" objects such as moving bridges or elevators. Also, non-stock Payload cart models may not be made invisible automatically. Both issues can be fixed server-side. 

More information and examples of fixes can be found in the [stt.cfg](https://github.com/akowald/StopThatTank/blob/master/addons/sourcemod/configs/stt/stt.cfg) file.
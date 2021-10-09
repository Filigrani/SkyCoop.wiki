### Sky Co-op API

Sky Co-op API this is part of Sky Co-op mod that allow other mods send and receive data packets over the multiplayer.

### Beginning
Add SkyCoop.dll to your references in your Visual Studio project. Everything is done! Everything that you need you can call with using SkyCoop.API class.

### Values  & Mehods
## `SkyCoop.API.m_ClientState` 
This is variable of type `SkyCoopClientState`, this equal `SkyCoopClientState.HOST` if you are host, `SkyCoopClientState.CLIENT` if you client that connected to server, and `SkyCoopClientState.NONE` if you not on server and not hosting anything.

## `SkyCoop.API.m_MyClientID `
This is variable of type `int`, contains your ID on the server (Host's always has ID 0). But make sure! ID isn't recalculating if someone has leave! This means if on server was players with ID 1, 2, 3, and then suddenly player with ID 2 has leave, player with ID 3 still will have ID 3, and new connected player will be ID 2 but not 4!

### Usage!
Let's go to practice! This code send an message if you press B on your keyboard.
I hope everything is well commented.

` 


        public static void SendTestMessage()
        {
            Packet _packet = null;

            if(SkyCoop.API.m_ClientState == SkyCoop.API.SkyCoopClientState.NONE) // If single player then do nothing.
            {
                return;
            }
            
            if(_packet == null)
            {
                if (SkyCoop.API.m_ClientState == SkyCoop.API.SkyCoopClientState.HOST)
                {
                    _packet = new Packet((int)ServerPackets.CUSTOM);
                }
                else if (SkyCoop.API.m_ClientState == SkyCoop.API.SkyCoopClientState.CLIENT)
                {
                    _packet = new Packet((int)ClientPackets.CUSTOM);
                }
            }
            _packet.Write("MODNAME_EVENTNAME"); //Name of event. This need to you was able to recognize what event has been received.
            _packet.Write("Hello this is test message"); //Data to send. Check out Write method's overloads there almost every basic types of data like bool, int, string, and etc.
            //You can write more than one data type per packet. Just call _packet.Write(AnyTypeOfDataThatSupportedatOverloads); and then read it in same order you send it.
            //Example:
            //_packet.Write("MYPERFECTMOD_EAT_SANDWICH");
            //_packet.Write(5); //How much sandwiches left
            //_packet.Write(true); //Sandwich was tasty
            //_packet.Write("Heavy"); //Who ate it.
            //_packet.Write("Sandwich is delicious"); //Message they said after ate.

            if (SkyCoop.API.m_ClientState == SkyCoop.API.SkyCoopClientState.HOST)
            {
                SkyCoop.API.SendDataToEveryone(_packet, SkyCoop.API.m_MyClientID, true); //Send data to everyone.
                //Host can send to everyone, or to specific client only.
                //SkyCoop.API.SendDataToEveryone(packet, IDofSender, ignoreSender)
                //Host can set IDofSender even to other client id, this will indicate other clients that it is packet not from the host, but from client which ID you specified. 
                //For example if you call SkyCoop.API.SendDataToEveryone(_packet, 1, false); This will send packet to everyone but not to client 1.
                //And every client that will get packet, will be indicated this is packet from client which ID you specified.
                //You can use this to transfer data from one client to another at the request of the sender, because Clients can't send data directly to other clients.
                //They can send only data to host, and then host can transfer that data to other client that requested sender.
                //To send data only to specific sender, just call SkyCoop.API.SendDataToClient(packet, from, to);
                //This will send data to only one client, and indicate them that this has been sended from client ID you have send.
                //SkyCoop.API.SendDataToClient(_packet, SkyCoop.API.m_MyClientID, 1);

                MelonLogger.Msg(ConsoleColor.Green, "Sending custom data message to everyone");
            }
            else if (SkyCoop.API.m_ClientState == SkyCoop.API.SkyCoopClientState.CLIENT)
            {
                SkyCoop.API.SendToHost(_packet);
                MelonLogger.Msg(ConsoleColor.Green, "Sending custom data message to host");
            }
        }

        public override void OnUpdate() // Simple example to send and message to every client 
        {
            if (InputManager.GetKeyDown(InputManager.m_CurrentContext, KeyCode.B))
            {
                if (SkyCoop.API.m_AllowMods == true)
                {
                    SendTestMessage();
                }
            }
        }
    }

    [HarmonyLib.HarmonyPatch(typeof(SkyCoop.API), "CustomEventCallback")]
    static class SkyCoop_HandleData
    {
        static void Postfix(SkyCoop.API __instance, Packet _pak, int from)
        {
            //We must read data in the same order in which we sent it. 
            //We did send first string with event name, next we have send string with message, so we should read data in same order.
            //You can write as much different types as you want, but you must read them in same order.
            //Example:
            //
            //We sending 
            //_packet.Write("MYPERFECTMOD_MEOW");
            //_packet.Write("Cat");
            //_packet.Write(5);
            //_packet.Write(true);
            //_packet.Write(new Vector3(1,2,3);
            //
            //We should read it such way
            //string EventName = _pak.ReadString();
            //string Who = _pak.ReadString();
            //int HowManyTimes = _pak.ReadInt();
            //bool Cute = _pak.ReadBool();
            //Vector3 Where = _pak.ReadVector3();
            string EventName = _pak.ReadString(); //First reading event name to know what we need to do with that.
            MelonLogger.Msg("Incoming packet with event name "+EventName);

            if (EventName == "MODNAME_EVENTNAME") //In case if we got packet with event name MODNAME_EVENTNAME
            {
                string message = _pak.ReadString();

                //'from' always -1 on client side, to recognize ID of client who have send that event you just need ReadInt() in the end after you done with reading ALL your data from packet.
                //ID of sender always packed automatically in the end of every packet client receives, you not need manualy write it to the packet.  
                //So, in that case, first I have read string EventName = _pak.ReadString(); and then string message = _pak.ReadString();
                ////And only after when read all data that I have write to the packet myself, now I am reading from = _pak.ReadInt();
                //But make sure this is client side! Because if is host, you not need do that, cause packet will not have ID of sender in the end.
                //Because 'from' already has correct ID.
                if (from == -1 && SkyCoop.API.m_ClientState == SkyCoop.API.SkyCoopClientState.CLIENT)
                {
                    from = _pak.ReadInt();
                }
                MelonLogger.Msg(ConsoleColor.Green, "Got message " + message + " from player with ID " + from);
            }
        }
    }
`

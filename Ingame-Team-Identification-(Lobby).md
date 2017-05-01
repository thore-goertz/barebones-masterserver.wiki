To make use of the Lobbyteams i added some code to get the player team information on the server instance.
In the "ModifiedNetworkManager.cs" u can than make use of that (for example in OnPlayerJoined)

<br>I recommend to override the OnPlayerJoined() in UnetGameRoom.cs with your own script and <br>maybe make your Own UnetMsfPlayer script etc.
<br> U should also be able to retrieve the LobbyMemberData directly in your "ModifiedNetworkManager.cs"
<br>This is just a dirty example :D but i will continue to work on the LobbyModule and add some clean scripts
```C#
private void OnPlayerJoined(UnetMsfPlayer player)
{      
    var playerGameObject = Instantiate(playerPrefab);   
    
    ....
  
    if(player.Team == "YourTeamA")
    {
       playerGameObject.GetComponent<PlayerController>().SetupTeamColor(Color.red);
    }
    else if(player.Team == "YourTeamB")
    {
       playerGameObject.GetComponent<PlayerController>().SetupTeamColor(Color.blue);
    }

    ....
    NetworkServer.AddPlayerForConnection(player.Connection, playerGameObject, 0);
}
```


### UnetMsfPlayer.cs
```C#   
public class UnetMsfPlayer
{
    public NetworkConnection Connection { get; private set; }
    public PeerAccountInfoPacket AccountInfo { get; set; }
    public string Team { get; set; }

    public UnetMsfPlayer(NetworkConnection connection, PeerAccountInfoPacket accountInfo)
    {
        Connection = connection;
        AccountInfo = accountInfo;
    }

    /// <summary>
    /// Set additional team properties
    /// </summary>
    /// <param name="connection"></param>
    /// <param name="accountInfo"></param>
    /// <param name="team"></param>
    public UnetMsfPlayer(NetworkConnection connection, PeerAccountInfoPacket accountInfo, string team)
    {
        Connection = connection;
        AccountInfo = accountInfo;
        this.Team = team;
    }

    public string Username { get { return AccountInfo.Username; } }
    public int PeerId { get { return AccountInfo.PeerId; } }

}
```


### UnetGameRoom.cs:291
```C#
protected virtual void OnPlayerJoined(UnetMsfPlayer player)
{
    Msf.Server.Lobbies.GetMemberData(Controller.RoomId, player.PeerId, (LobbyMemberData, errorMsg) =>
    {
        if (LobbyMemberData == null)
        {
            Logger.Error("Failed to get LobbyMemberData " + player.PeerId + "" +
                         ". Error: " + errorMsg);
        }else
        {
            player.Team = LobbyMemberData.Team;
            Debug.Log("LobbyMemberData: " + LobbyMemberData.Team);
        }            
    });        
                
    // Add to lookups
    PlayersByPeerId[player.PeerId] = player;
    PlayersByUsername[player.Username] = player;
    PlayersByConnectionId[player.Connection.connectionId] = player;

    if (PlayerJoined != null)
        PlayerJoined.Invoke(player);
}
```
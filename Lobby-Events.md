| Name                        | Fired When                                                                        | Returns                         |
|-----------------------------|-----------------------------------------------------------------------------------|---------------------------------|
| createLobby                 | A new lobby is created                                                            | Lobby                           |
| updateLobby                 | A lobby is updated                                                                | Property, Lobby                 |
| closeLobby                  | A lobby is closed                                                                 | Lobby                           |
| lockLobby                   | A lobby is locked                                                                 | Lobby                           |
| unlockLobby                 | A lobby is unlocked                                                               | Lobby                           |
| lobbyTimeout                | A lobby is timed out                                                              | Lobby, Timeout                  |
| setTimeout                  | A lobby's timeout is set                                                          | Lobby, Timeout                  |
| resetTimeout                | A lobby's timeout is reset                                                        | Lobby, Timeout                  |
| clearTimeout                | A lobby's timeout is cleared                                                      | Lobby                           |
| setDefaultTimeout           | A default timeout is set                                                          | DefaultTimeout                  |
| clearDefaultTimeout         | A default timeout is cleared                                                      | None                            |
| createLobbyValue            | A new lobby value is created                                                      | Value, Lobby                    |
| updateLobbyValue            | A lobby value is updated                                                          | Property, Value, Lobby          |
| createStarterLobbyValue     | A new value is created with a new instance or using new inst.StarterLobbyValue    | Value                           |
| updateStarterLobbyValue     | A starter lobby value is updated                                                  | Property, Value                 |
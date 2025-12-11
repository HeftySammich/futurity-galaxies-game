# Futurity Galaxies MVP – 98 Atomic Tasks

## Phase 0: Project Setup (Tasks 1–10)
1. Create new Unity 2023.2+ LTS project (URP template)
2. Set Company Name = "Futurity Galaxies", Product Name = "Futurity Galaxies"
3. Window → Package Manager → Add Mirror from OpenUPM (latest stable)
4. Add UI Toolkit package via Package Manager
5. Add TextMeshPro via Package Manager
6. Add DOTWEEN (free) via Package Manager
7. Create folder structure exactly as in previous doc (all empty folders)
8. Create Bootstrap scene → add to Build Settings as scene 0
9. Create MainMenu scene → add to Build Settings as scene 1
10. Create GameTable scene → add to Build Settings as scene 2

## Phase 1: Core Framework & Services (11–25)
11. Create `Core/ServiceLocator.cs` (simple singleton registry)
12. Create `Core/GameEvents.cs` (static C# events for decoupling)
13. Create `Core/Auth/AuthManager.cs` (empty singleton, registers itself to ServiceLocator)
14. Create `Core/Services/AudioService.cs` (empty singleton)
15. Create `Core/Services/HederaService.cs` (empty singleton)
16. Create `Core/Services/UIManager.cs` (empty singleton)
17. Create `Core/Utils/Extensions/` folder (empty)
18. In Bootstrap scene: add empty GameObject "GameSystems", attach script Bootstrapper.cs that initializes ServiceLocator + all singletons
19. Test: Play Bootstrap scene → no errors in console
20. Add Git repository + first commit "Initial clean project + folder structure"
21. Create `Core/Networking/NetworkManagerHG.cs` inheriting from Mirror.NetworkManager
22. Drag NetworkManagerHG into Bootstrap scene (persist via DontDestroyOnLoad)
23. Add simple Host / Client buttons in Bootstrap (temporary) that call NetworkManagerHG.singleton.StartHost() and StartClient()
24. Test: Start Host → green "Server Active", then second instance Start Client → "Connected"
25. Add Mirror "Player" prefab (empty for now) and assign to NetworkManagerHG

## Phase 2: Wallet Connect Stub (26–35)
26. Create `Core/Auth/WalletConnector.cs` (singleton)
27. Add public string ConnectedAccountId (with property drawer)
28. Add public bool IsConnected => !string.IsNullOrEmpty(ConnectedAccountId)
29. Add public UnityEvent<string> OnWalletConnected
30. Add dummy method ConnectWallet_Dummy() that sets ConnectedAccountId = "0.0.12345" and fires event
31. In Bootstrap scene, add UI Button "Connect Wallet (Dummy)" → calls WalletConnector.ConnectWallet_Dummy()
32. Add TMP_Text field to display "Account: {ConnectedAccountId}"
33. Test: Click button → text updates to "Account: 0.0.12345"
34. Add dummy method DisconnectWallet() that clears account and fires OnWalletDisconnected
35. Add Disconnect button and test

## Phase 3: Supabase Auth Stub (36–45)
36. Create Supabase project (free tier) → note URL & anon key
37. In Unity, add Supabase Unity SDK via git URL in Package Manager
38. Create `Core/Auth/SupabaseManager.cs` (singleton)
39. Initialize Supabase client in Awake with URL + anon key (hardcoded for now)
40. Add method SignInWithWalletDummy() that calls client.Auth.SignIn(Supabase.Gotrue.Provider.Custom) with dummy token
41. On successful sign-in → store user.id and fire GameEvents.OnPlayerLoggedIn
42. In AuthManager, subscribe to OnWalletConnected → call SupabaseManager.SignInWithWalletDummy()
43. Add debug log "Supabase logged in as {user.id}"
44. Test full flow: Connect Wallet (dummy) → auto Supabase login → logs appear
45. Add logout flow (clear everything)

## Phase 4: Card Data Foundation (46–60)
46. Create `Cards/Data/CardData.cs` ScriptableObject with fields: string cardId, string name, string type, string rarity, Sprite artwork
47. Create `Cards/Data/CardDatabase.cs` ScriptableObject with List<CardData> allCards
48. Create menu item "Assets/Create/Card Database" → create CardDatabase.asset in Cards/Data
49. Manually create 5 dummy cards in CardDatabase (Common1–5) with unique cardId = "futurity.1" etc.
50. Create `Cards/Card.cs` MonoBehaviour (will go on card prefab)
51. Add public CardData data field
52. Create `Cards/Prefabs/CardPrefab.prefab` (3D plane or quad)
53. Add Card.cs + MeshRenderer + TMP_Text for name
54. Create `Cards/CardRenderer.cs` – in OnEnable() sets material texture = data.artwork, text = data.name
55. Drag CardRenderer onto CardPrefab
56. Create test scene CardTest.unity
57. In CardTest, create empty → script CardTestSpawner that in Start() instantiates CardPrefab for each card in CardDatabase
58. Test: Play CardTest → 5 beautiful cards appear with correct art/name
59. Add hover scale effect using DOTWEEN in CardRenderer.OnMouseEnter/Exit
60. Test hover works

## Phase 5: Tabletop Zones (61–75)
61. In GameTable scene, create Table GameObject (big plane, wood material)
62. Create Zone prefab (empty GameObject with BoxCollider + Zone.cs script)
63. Zone.cs: public string zoneName, public List<Card> cards = new()
64. Add OnTriggerEnter/Exit to auto-add/remove cards (for testing)
65. Create 6 zones: Deck, Hand, Battlefield, Graveyard, Exile, Command
66. Position them nicely on table
67. Create HandManager.cs (singleton) with List<Card> handCards
68. When card enters Hand zone → add to HandManager + fan layout using DOTWEEN
69. Create simple script to deal 7 cards from deck zone to hand zone on keypress "D"
70. Test: Enter GameTable scene → press D → 7 cards smoothly move to hand and fan out
71. Add right-click on card in hand → "Play to Battlefield" (just moves to Battlefield zone)
72. Add visual highlight on hover (outline shader or simple scale)
73. Add card dragging with mouse (OnMouseDown/Drag/Up)
74. On mouse up → snap to nearest zone or return to previous
75. Test full drag & drop between hand ↔ battlefield

## Phase 6: Mirror Networking Basics (76–90)
76. In NetworkManagerHG, enable "Auto Create Player"
77. Create PlayerController.cs → add to Player prefab
78. PlayerController: public override void OnStartLocalPlayer() → GameEvents.OnLocalPlayerSpawned?.Invoke()
79. Make Card.cs inherit from NetworkBehaviour
80. Add [SyncVar] public string ownerAccountId
81. Add Command CmdPlayCard(GameObject cardObj) → moves card to battlefield (server authority)
82. In CardRenderer right-click → if isMine → send CmdPlayCard
83. Test: Host + 1 Client → only owner can play their cards, other sees movement
84. Make zones show only opponent’s cards as back (simple flip)
85. Add NetworkTransform to Card prefab for smooth movement
86. Test dragging cards in multiplayer → smooth for both players
87. Add turn system: simple bool isMyTurn SyncVar + UI indicator
88. Add "End Turn" button (only active when isMyTurn)
89. CmdEndTurn → switch turn + broadcast
90. Test full turn flow in 2-player game

## Phase 7: Real NFT Ownership (91–98)
91. Replace dummy cards with real Futurity Galaxies NFT token IDs (ask team for 5 test token serials)
92. In HederaService, add method async Task<List<string>> GetOwnedNFTSerials(string accountId)
93. Use Hedera Mirror Node REST API (GET /api/v1/tokens/{tokenId}/nfts?account.id={acc})
94. On successful Supabase login → call GetOwnedNFTSerials(ConnectedAccountId)
95. Filter CardDatabase to only show cards whose serial is in owned list
96. Update Collection screen (simple scroll list for MVP) to show only owned cards
97. DeckBuilder: only allow adding owned cards (grey out others)
98. Final MVP test: connect real HashPack wallet → login → only see/play owned NFT cards in game

**MVP IS NOW COMPLETE**

You now have:
- Wallet connect (real or dummy)
- NFT ownership verification
- Full tabletop with drag & drop
- Multiplayer (2 players)
- Turn system
- Playable cards you actually own

From here you can ship a closed alpha tomorrow.

Next phases (post-MVP): matchmaking, deck builder UI, real Blade/HashPack integration, animations, sound, collection grid, physical card scanning, ranked, etc.

Good luck – you’re going to crush this!
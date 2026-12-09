WALTZ AND JAM VR - v0.1.4 (WIP)
=========================

<img width="1086" height="1448" alt="Waltz and Jam" src="https://github.com/user-attachments/assets/97cd2697-6ba4-4083-b22d-1f3b14991f6d" />



Install
-
unzip to game folder, only tested with virtual desktop XR,



VIEWS (RIGHT STICK CLICK)
-
  - Click            = next view: FIRST PERSON (Waltz's eyes) -> THIRD PERSON GAME CAMERA (you are where the game's
                       camera is and turn with it) -> THIRD PERSON FOLLOW (behind Waltz; the right stick turns you)
    
  - Hold 0.6 s       = jump between first and third person
  
  - Follow view: [View] FollowSide moves you left (-) / right (+), also FollowDistance / FollowHeight (VR settings menu too).
    
  - Cut-scenes always use the game's camera.

CONTROLS (gameplay)
-
  Left stick ............. walk (relative to where you look)
  
  Left grip + left stick . d-pad
  
  Right stick left/right . turn (snap\smooth) 
  
  Right stick UP = LB 
  
  Right stick DOWN = the game's R3
  
  (option: swap X and B - the swing stays the attack)
  
  Y tapped = Y, Y HELD 0.6 s = laser on / off
  
  X + Y = Start (pause)   left grip + Y = Back  
  
  Left stick click = L3
  
  SWING the right controller fast = X (attack) 
  
  Both stick clicks = re-centre (hold 1.2 s = VR settings menu)
  
  Menus: both sticks + buttons work like an Xbox controller.

  - Standing still, Waltz attacks where your RIGHT controller points.
  - Waltz's arms follow your controllers (in third person she copies your arm movements), her weapon / toy is in her
    right hand.
  - Talking: only the words float in front of you ([UI] DialogWordsOnly). Full-screen flashes / screen grabs are hidden
    in play ([UI] HideFullScreenPictures).
  - First person: only Waltz's head is hidden - you see her arms (following your controllers), weapon and body
    ([View] HideHeadOnlyInFirstPerson; HideWholeBodyInFirstPerson = false by default).
  - Damage multipliers: [Combat] DamageDealtMultiplier / DamageTakenMultiplier (also in the VR settings menu).

SETTINGS
-
  BepInEx\config\waltzandjam.vr.cfg (changes apply live) or the VR settings menu in the headset.
  [Controls] SwapXAndB, [Controls.Pad] every button, [View] views, [Arms] arms / weapon, [Combat] damage.

  unzip to game folder, only tested with virtual desktop XR,


Disable: to disable Mod rename winhttp.dll to winhttp.dll.bak

[VR Mod Manager](https://github.com/King-EJ/VR-Mod-Manager/releases/tag/VRModManager)

LICENSES
-
Uses Astien's OpenXR bridge. Free, non-commercial.


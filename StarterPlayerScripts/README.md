# StarterPlayerScripts
- I am going to read through `StarterPlayerScripts` to get a better idea of how ROBLOX runs everything under the hood.
- Either this will go great or horrible or I'll quit. Hopefully I won't quit.
- Anyways here is where I will put my quick reference, my guide. We Pray.
- This is going by loose Breadth First Search.
    - I will generate a type annotation of a module, then I will add all unfamiliar terms to a queue in the order they appear (well, as close as I can without it making no sense)
    - I will then generate type annotations for the first item in the queue, again adding unfamiliar terms to the back of the queue.
    - Repeat until I've crawled through the whole of `StarterPlayerScripts` or died trying.

## Note
- Methods will be denoted as a class method with a colon and as a static method with a dot (in luau style!)

# PlayerScripts
- An Instance, not a script.
- Has [roblox documentation](https://create.roblox.com/docs/reference/engine/classes/PlayerScripts#RegisterComputerCameraMovementMode) too so don't even trip

# PlayerScriptsLoader.client.luau
- Loads `PlayerModule/init.luau`.

# PlayerModule/init.luau
- Represents a player (has a camera and controls).
- The module script itself returns `PlayerModule.new()`, which is strange.

## Fields
### cameras: CameraModule
### controls: ControlModule

## Methods
### new(): PlayerModule
### GetCameras(self: PlayerModule): CameraModule
### GetControls(self: PlayerModule): ControlModule
### GetClickToMoveController(self: PlayerModule): typeof(self.controls:GetClickToMoveController())

# PlayerModule/CameraModule/init.luau
- Handles all the players' camera controls.
- Will throw an error if run on the server (asserts that Players.LocalPlayer must exist).
- Adds all Control Modes and Camera Modes to the Roblox User Settings screen (Esc)
- Is a **Singleton**, calls `CameraModule.new` and returns an empty table.
- ***TODO:*** There are also some FFlags which idk about ig i'll come back to it

## Types
- It says that these types are placeholders
### type Generic = any
### type GenericOptional = any?

## Constants
### local PLAYER_CAMERA_PROPERTIES = {...}
```
"CameraMinZoomDistance",
"CameraMaxZoomDistance",
"CameraMode",
"DevCameraOcclusionMode",
"DevComputerCameraMode", (Corresponds to StarterPlayer.DevComputerCameraMovementMode)
"DevTouchCameraMode", (Corresponds to StarterPlayer.DevTouchCameraMovementMode)

-- Character movement mode
"DevComputerMovementMode",
"DevTouchMovementMode",
"DevEnableMouseLock", (Corresponds to StarterPlayer.EnableMouseLockOption)
```

### local USER_GAME_SETTINGS_PROPERTIES = {...}
```
"ComputerCameraMovementMode",
"ComputerMovementMode",
"ControlMode",
"GamepadCameraSensitivity",
"MouseSensitivity",
"RotationType",
"TouchCameraMovementMode",
"TouchMovementMode",
```

## Fields
### CameraModule.activeCameraController: GenericOptional
### CameraModule.activeMouseLockController: GenericOptional
### CameraModule.activeOcclusionModule: GenericOptional
### CameraModule.activeTransparencyController: Generic
### CameraModule.cameraSubjectChangedConn: RBXScriptConnection?
### CameraModule.cameraTypeChangedConn: RBXScriptConnection?
### CameraModule.connectionUtil: ConnectionUtil.ConnectionUtil?
### CameraModule.currentComputerCameraMovementMode: Enum.ComputerCameraMovementMode? | Enum.DevComputerCameraMovementMode?
### CameraModule.occlusionMode: Enum.DevCameraOcclusionMode?

## Methods
### CameraModule.new()
- Standard `new()` function. Instantiates a bunch of fields, toggles certain parts of the code based on your FFlags (whatever that means), and creates a bunch of connections tying the lifespan of the instantiated stuff to the player and certain actions they can take (like plugging in a controller or switching camera type in menu)

### CameraModule:GetCameraMovementModeFromSettings(): Enum.ComputerCameraMovementMode | Enum.DevComputerCameraMovementMode
- Simple getter function. Uses some `CameraUtils` functions to convert camera touch enum to 'standard'. Whatever that means!
- Apparently there's a setting called `Enum.DevComputerCameraMovementMode.UserChoice` that if enabled lets the user pick their camera mode.

### CameraModule:ActivateOcclusionModule(occlusionMode: Enum.DevCameraOcclusionMode)
- Occlusion is how the camera handles objects that get between the camera and the subject.
- The occlusion modes are `Poppercam`/`Zoom` (zoom into the subject) and `Invisicam` (make objects between them semi-transparent)
- It seems like any instantiated occlusion modules are saved in `instantiatedOcclusionModules`, indexed by the instance of the ModuleScript
- Only sends modules what they need. Invisicam only needs the local player's character, so it branches off with an if statement and doesn't send anything else.
- You could probably create your own custom occlusion script and put a reference directly to it in this script.

### CameraModule:ShouldUseVehicleCamera(): boolean
- You should only use Vehicle Camera if all the following conditions are true:
    - The camera type is `Custom` or `Follow`.
    - There is a camera subject and it is a `VehicleSeat` instance.
    - The occlusion mode is NOT `Invisicam`.

### CameraModule:ActivateCameraController()
- Apparently there's a legacy camera type at `workspace.CurrentCamera.CameraType`. It also gets a camera movement mode at `self:GetCameraMovementModeFromSettings()`.
- All of the legacy camera types are handled individually and mapped to modern camera movement modes if possible.
- If a camera type is unable to be mapped, the `LegacyCamera` module is used.
- Otherwise a camera module is assigned from the camera movement mode, which is then activated. Old camera modules are deactivated but not destroyed.

### CameraModule:OnCameraSubjectChanged()
- Calls `self.activeTransparencyController:SetSubject(cameraSubject)` and `self.activeOcclusionModule:OnCameraSubjectChanged(cameraSubject)` if they exist, then calls `self:ActivateCameraController()`.

### CameraModule:OnCameraTypeChanged(newCameraType: Enum.CameraType)
- If the new camera type is Scriptable and `UserInputService.MouseBehavior` is `LockCenter` the method `CameraUtils.restoreMouseBehavior()` is called. Regardless, `self:ActivateCameraController()` is called.
    - Callback of `currentCamera:GetPropertyChangedSignal("CameraType")`

### CameraModule:OnCurrentCameraChanged()
- Asserts that `workspace.CurrentCamera` exists. Disconnects `self.cameraSubjectChangedConn` and `self.cameraTypeChangedConn`, then reconnects them using `self:OnCameraSubjectChanged()` and `self:OnCameraTypeChanged(currentCamera.CameraType)`
- It seems that `self.cameraSubjectChangedConn` is a connection that listens to `workspace.CurrentCamera.CameraSubject` and calls `self:OnCameraSubjectChanged()` and `self.cameraTypeChangedConn`, listens to `workspace.CurrentCamera.CameraType` and calls `self:OnCameraTypeChanged()`

### CameraModule:OnLocalPlayerCameraPropertyChanged(propertyName: string)
- Accepts an entry from `PLAYER_CAMERA_PROPERTIES`, doing the following:
    - `CameraMode`: only handles switching to and from first person view.
        - For some reason this is the snippet:
        ```lua
        -- Note: The case "Classic" is used for all other views and does not correspond only to the ClassicCamera module
        if Players.LocalPlayer.CameraMode == Enum.CameraMode.LockFirstPerson then
            -- Locked in first person, use ClassicCamera which supports 
            if not self.activeCameraController or self.activeCameraController:GetModuleName() ~= "ClassicCamera" then
                self:ActivateCameraController()
            end

            if self.activeCameraController then
                self.activeCameraController:UpdateForDistancePropertyChange()
            end
        end
        ```
        - I don't know how this switches to ClassicCamera. Whatever!
        - Anyways in the context of `CameraMode`, `Classic` just means not `LockFirstPerson` (`Enum.CameraMode` only has two members ig)
    - `DevComputerCameraMode or DevTouchCameraMode`: simply calls `self:ActivateCameraController()`
    - `DevCameraOcclusionMode`: calls `self:ActivateOcclusionModule(Players.LocalPlayer.DevCameraOcclusionMode)`
    - `CameraMinZoomDistance or CameraMaxZoomDistance`: calls self.activeCameraController:UpdateForDistancePropertyChange()
    - `DevTouchMovementMode or DevComputerMovementMode`: noop
    - `DevEnableMouseLock`: contains no code, just the following comment:
    ```
    This is the enabling/disabling of "Shift Lock" mode, not LockFirstPerson (which is a CameraMode)
    Note: Enabling and disabling of MouseLock mode is normally only a publish-time choice made via
    the corresponding EnableMouseLockOption checkbox of StarterPlayer, and this script does not have
    support for changing the availability of MouseLock at runtime (this would require listening to
    Player.DevEnableMouseLock changes)
    ```

### CameraModule:OnUserGameSettingsPropertyChanged(propertyName: string)
- Simply calls `self:ActivateCameraController()` if the `propertyName` is `ComputerCameraMovementMode` or `TouchCameraMovementMode`

### CameraModule:OnPreferredInputChanged()
- Calls `self:ActivateCameraController()` (why even is this a method.)

### CameraModule:Update(dt: number)
- Exits immediately if no `self.activeCameraController`.
- Calls the following methods on `self.activeCameraController()`:
    - `UpdateMouseBehavior()`
    - `Update()`, which returns `newCameraCFrame` and `newCameraFocus`
    - If there is an occlusion module and it is not marked for being skipped, then call `self.activeOcclusionModule:Update(dt, newCameraCFrame, newCameraFocus)`. Replace `newCameraCFrame` and `newCameraFocus` with the things it returns
- Sets `workspace.CurrentCamera` CFrame and Focus to the above variables
- Call Update on `self.activeTransparencyController` if it exists
- Calls the `CameraInput` module's `resetInputForFrameEnd` function
- I assume this function is bound to `RenderStepped` or whatever tf it is nowadays

### CameraModule:OnCharacterAdded(char: Model, player: Player)
- Calls `self.activeOcclusionModule:CharacterAdded()`.

### CameraModule:OnCharacterRemoving(char, player)
- Calls `self.activeOcclusionModule:CharacterRemoving()`.

### CameraModule:OnPlayerAdded(player: Player)
- If the `FFlagUserPlayerConnectionMemoryLeak` is on, does something weird with `self.connectionUtil`. idrk i dont think it matters idk what FFlags are like I said
- Otherwise just connects `player.CharacterAdded` and `player.CharacterRemoving` to `self` methods `OnCharacterAdded` and `OnCharacterRemoving`

### CameraModule:OnPlayerRemoving(player: Player)
- If the FFlag thing happened it calls some `self.connectionUtil` to specially disconnect I assume

### CameraModule:OnMouseLockToggled()
- If there is a mouse lock controller:
    - get the offset and whether the mouse is locked or not (`self.activeMouseLockController:GetIsMouseLocked()` and `self.activeMouseLockController:GetMouseLockOffset()`)
    - set them for the `activeCameraController` (`self.activeCameraController:SetIsMouseLocked()` and `self.activeCameraController:SetMouseLockOffset()`)

# PlayerModule/CameraModule/CameraUtils.luau

# PlayerModule/CameraModule/CameraInput.luau
# PlayerModule/CameraModule/ClassicCamera.luau
# PlayerModule/CameraModule/OrbitalCamera.luau
# PlayerModule/CameraModule/LegacyCamera.luau
# PlayerModule/CameraModule/VehicleCamera.luau
# PlayerModule/CameraModule/VRCamera.luau
# PlayerModule/CameraModule/VRVehicleCamera.luau
# PlayerModule/CameraModule/Invisicam.luau
# PlayerModule/CameraModule/Poppercam.luau
# PlayerModule/CameraModule/TransparencyController.luau
# PlayerModule/CameraModule/MouseLockController.luau

# PlayerModule/ControlModule/init.luau

# PlayerModule/CommonUtils/CameraWrapper.luau
# PlayerModule/CommonUtils/CharacterUtil.luau
# PlayerModule/CommonUtils/ConnectionUtil.luau
# PlayerModule/CommonUtils/FlagUtil.luau

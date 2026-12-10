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
```luau
t = {
    "CameraMinZoomDistance",
    "CameraMaxZoomDistance",
    "CameraMode",
    "DevCameraOcclusionMode",
    "DevComputerCameraMode",    -- (Corresponds to StarterPlayer.DevComputerCameraMovementMode)
    "DevTouchCameraMode",       -- (Corresponds to StarterPlayer.DevTouchCameraMovementMode)

    -- Character movement mode
    "DevComputerMovementMode",
    "DevTouchMovementMode",
    "DevEnableMouseLock",       -- (Corresponds to StarterPlayer.EnableMouseLockOption)
}
```

### local USER_GAME_SETTINGS_PROPERTIES = {...}
```luau
t = {
    "ComputerCameraMovementMode",
    "ComputerMovementMode",
    "ControlMode",
    "GamepadCameraSensitivity",
    "MouseSensitivity",
    "RotationType",
    "TouchCameraMovementMode",
    "TouchMovementMode",
}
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
        ```luau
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
- Buncha math utility functions.

## Subclass: CameraUtils.Spring
- Critically damped spring class for fluid motion effects.
- Uses a really cool pattern I've never seen before for luau subclasses:
```luau
local Class = {}
Class.__index = Class

local Subclass = {}
do
    Subclass.__index = Subclass

    function Subclass.new(arg)
        local self = {}
        self.field = arg
        setmetatable(self, Subclass)
    end

    function Subclass.method(self: Subclass)
        print(self.field)
    end
end

Class.Subclass = Subclass
```
- Will probably use this in the future. idk why you do a `do ... end` block. maybe so you can fold it?

### Fields
```luau
Spring.freq
Spring.goal
Spring.pos
Spring.vel
```

### Spring.new(freq: number, pos: Vector3): Spring
- Initializes self.freq to `freq`, sets `self.vel` to 0, and sets `self.goal` and `self.pos` to `pos`

### Spring.step()
- fuck if ik. probably something springy?

## Methods
### CameraUtils.map(x: number, inMin: number, inMax: number, outMin: number, outMax: number): number
- maps a value from one range to another (THIS IS HUGE. IVE GENUINELY BEEN LOOKING FOR THIS.)
```luau
function CameraUtils.map(x: number, inMin: number, inMax: number, outMin: number, outMax: number): number
    return (x - inMin)*(outMax - outMin)/(inMax - inMin) + outMin
end
```

### CameraUtils.mapClamp(x: number, inMin: number, inMax: number, outMin: number, outMax: number): number
- map, but the output cannot be bigger than `outMax` or smaller than `outMin`.

### CameraUtils.getLooseBoundingSphere(parts: {BasePart})
- Ritter's loose bounding sphere algorithm
- ***TODO:*** figure out what ts does???

### CameraUtils.sanitizeAngle(a: number): number
- Accepts an angle `a` in radians and returns that angle in a range from [-pi, pi)

### CameraUtils.Round(num: number, places: number): number
- Rounds `num` to `places`.

### CameraUtils.IsFinite(val: number): boolean
- Returns true if `val` is not NaN, math.huge or -math.huge

### CameraUtils.IsFiniteVector3(vec3: Vector3): boolean
- Returns true if each component of `vec3` is finite (following `CameraUtils.IsFinite`)

### CameraUtils.GetAngleBetweenXZVectors(v1: Vector3, v2: Vector3): number
- okay this is gonna take so much explaining.
- basically this uses linear algebra and vector calculations to get the angle between the X and Z components of `v1` and `v2`
- to get the angle between two vectors, you take the arctangent of their cross product over their dot product:
    - the cross product is found by multiplying the opposite components of each vector, and then subtracting them
    - the dot product is found by multiplying matching components of each vector, and then adding them
- therefore, to get the angle between the x and z components, do:
```luau
local v1: Vector3
local v2: Vector3

local cross = v1.X * v2.Z - v1.Z * v2.X
local dot = v1.X * v2.X - v1.Z * v2.Z
local theta = math.atan(cross / dot)
-- However, this will give you an angle between 0 and pi radians.
-- To get an angle between -pi/2 and pi/2 radians (so you can know the direction of rotation),
-- use `math.atan2` instead
local signedTheta = math.atan2(cross, dot)
```

### CameraUtils.RotateVectorByAngleAndRound(camLook: Vector3, rotateAngle: number, roundAmount: number): number
- By 'angle,' it means 'XZ angle'
- Also there's a 0% chance this works dude. It never converts to degrees lmao
- yeah no it just doesn't work.

### local function SCurveTranform(t: number)
- TRANSFORM. GODDAMMIT ALLYOURBLOX
- dude istg i gotta learn a new concept every 3 seconds in this fkn util module
- ok i have no idea what this could possibly be for.

### local function toSCurveSpace(t: number)
- same with this

### local function toSCurveSpace(t: number)
- and this

### function CameraUtils.GamepadLinearToCurve(thumbstickPosition: Vector2)
- and this. it uses the above shit tho so

### function CameraUtils.ConvertCameraModeEnumToStandard(enumValue:
- hey ive heard of this one! it's like 60 lines holy shit how many enums are there???
- pretty self explanatory tho

### local function getMouse()
- literally just a safe wrapper around `game:GetService("Players").LocalPlayer:GetMouse()` that waits until the player spawns in
- Uses `GetPropertyChangedSignal`, this really seems like a good method I should use it more
```luau
local lp = game:GetService("Players").LocalPlayer
if not lp then
    game:GetService("Players"):GetPropertyChangedSignal("LocalPlayer"):Wait()
    lp = game:GetService("Players").LocalPlayer
end
```

### function CameraUtils.setMouseIconOverride(icon: string)
- Changes `Mouse.Icon` to `icon` with extra steps:
    - There are two module local variables, `savedMouseIcon` and `lastMouseIconOverride`.
    - If `Mouse.Icon` is ***NOT*** equal to the `lastMouseIconOverride`, save `Mouse.Icon` into `savedMouseIcon`.
    - Before setting the mouse icon, `icon` is saved into `lastMouseIconOverride`.
        - `savedMouseIcon` and `lastMouseIconOverride` are initialized as `nil`, so `savedMouseIcon` will be set to `Mouse.Icon` the first time this method is called.
- Pair method with `restoreMouseIcon`.

### function CameraUtils.restoreMouseIcon()
- If `lastMouseIconOverride` is `Mouse.Icon` (another script did ***NOT*** override it), then set it to `savedMouseIcon`
- Pair method with `setMouseIconOverride`.
- You could do the following sequence:
    - call `setMouseIconOverride`. This will save the previous mouse icon to `savedMouseIcon`, and the new one to `lastMouseIconOverride`
    - call `restoreMouseIcon()`. This will clear `lastMouseIconOverride`, and set the mouse icon back to `savedMouseIcon`.

### function CameraUtils.setMouseBehaviorOverride(value: Enum.MouseBehavior)
- Literally the same thing as `setMouseIconOverride` but for `UserInputService.MouseBehavior`.
- Pair method with `restoreMouseBehavior`.

### function CameraUtils.restoreMouseBehavior()
- The same thing as `restoreMouseIcon` but for `UserInputService.MouseBehavior`.
- Pair method with `setMouseBehaviorOverride`.

### function CameraUtils.setRotationTypeOverride(value: Enum.RotationType)
- The same thing as `setMouseIconOverride` but for `UserGameSettings.RotationType`.
- Pair method with `restoreRotationType`.

### function CameraUtils.restoreRotationType()
- The same thing as `restoreMouseIcon` but for `UserGameSettings.RotationType`.
- Pair method with `restoreRotationType`.
- This is an interesting pattern. I'll refer to it as the ***override/restore pattern***.

# PlayerModule/CameraModule/CameraInput.luau
- Oh boy a nonstrict module we're fucked
- AND it uses that weird `do ... end` pattern to define the WHOLE MODULE wtf?
- Ok but this just seems to be the controls for the camera as a whole. that's p useful this'll be a good read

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

A typical apt xml looks like this:

```xml
<?xml version="1.0" encoding="UTF-8"?><aptdata>
  <movieclip screensizex="1365" screensizey="768" unknown="33">
    <imports>
      <import name="importname" movie="moviepath" character="3"/>
    </imports>
    <exports>
      <export character="7" name="exportname"/>
    </exports>
    <frames>
      <frame id="0">
        <background color="-1"/>
        <action><![CDATA[
          ActionPlay
          ActionEnd
        ]]></action>
        <action><![CDATA[
          ActionStop
          ActionEnd
        ]]></action>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="1" character="3" ... >
          <poname name="objetname"/>
        </placeobject>
      </frame>
    </frames>
  </movieclip>
  
  <image id="1" ... />
  <shape id="2" ... />
  <empty id="3" ... />
  <font id="4" ... />
  <edittext id="5" ... />
  <button id="6" ... />
  <sprite id="7" ... />
</aptdata>
```
There is one root node, aptdata. The first child of aptdata is called movieclip, there is only one per xml. There are none to many resource nodes after movieclip, they are called "characters". Each character has an unique id, which equals to their postion, for example, the first one is 1, the second one is 2, and so on, this can not be changed without moving the node. 

See [[list of all apt xml node types]].

An example, TacticalHUD.apt, is shown below.
```xml
<?xml version="1.0" encoding="UTF-8"?><aptdata>
  <movieclip screensizex="1365" screensizey="768" unknown="33">
    <imports>
      <import name="Dummy" movie="../../common/hud/ig_libHUD" character="3"/>
      <import name="SimpleRenderingSurface" movie="../../common/hud/ig_libHUD" character="4"/>
      <import name="WhiteRectangle" movie="../../common/hud/ig_libHUD" character="33"/>
      <import name="HelpBoxSite" movie="HelpBox" character="42"/>
      <import name="InputShield" movie="../../common/hud/ig_libHUD" character="46"/>
      <import name="LoadMovieStage" movie="../../common/hud/ig_libHUD" character="47"/>
    </imports>
    <exports>
      <export character="2" name="SubtitleRenderingSurfaceContentPlaceholder"/>
      <export character="2" name="SubtitleRenderingSurfaceContentPlaceholder"/>
    </exports>
    <frames>
      <frame id="0">
        <background color="-10066330"/>
        <action><![CDATA[
          function Hide()
            EAPushValueOfVar "letterBoxLayer"
            EAPushConstant "_visible"
            EAPushFalse
            ActionSetMember
            EAPushValueOfVar "hideMainCount"
            EAPushConstant "hideMainCount"
            EAPushValueOfVar "hideMainCount"
            ActionIncrement
            ActionSetVariable
            EAPushZero
            ActionNewEquals
            ActionLogicalNot
            ActionBranchIfTrue label0
            EAPushValueOfVar "main"
            EAPushConstant "_visible"
            EAPushFalse
            ActionSetMember
            EAPushValueOfVar "upperSidebarLayer"
            EAPushConstant "_visible"
            EAPushFalse
            ActionSetMember
          label0:
            EAPushValueOfVar "selectionFeedbackSurface"
            EAPushConstant "_visible"
            EAPushFalse
            ActionSetMember
            EAPushValueOfVar "floatingTextSurface"
            EAPushConstant "_visible"
            EAPushFalse
            ActionSetMember
          end
          function Show()
            EAPushValueOfVar "letterBoxLayer"
            EAPushConstant "_visible"
            EAPushTrue
            ActionSetMember
            EAPushConstant "hideMainCount"
            EAPushValueOfVar "hideMainCount"
            ActionDecrement
            ActionSetRegister 0
            ActionSetVariable
            EAPushRegister 0
            EAPushZero
            ActionNewEquals
            ActionLogicalNot
            ActionBranchIfTrue label1
            EAPushValueOfVar "main"
            EAPushConstant "_visible"
            EAPushTrue
            ActionSetMember
            EAPushValueOfVar "upperSidebarLayer"
            EAPushConstant "_visible"
            EAPushTrue
            ActionSetMember
          label1:
            EAPushValueOfVar "selectionFeedbackSurface"
            EAPushConstant "_visible"
            EAPushTrue
            ActionSetMember
            EAPushValueOfVar "floatingTextSurface"
            EAPushConstant "_visible"
            EAPushTrue
            ActionSetMember
          end
          function FadeIn()
            ActionGotoLabel "_fadeIn"
            ActionPlay
            EAPushValueOfVar "letterBoxVisible"
            EAPushFalse
            ActionNewEquals
            ActionDup
            ActionBranchIfTrue label2
            ActionPop
            EAPushValueOfVar "showRadarDuringLetterBox"
            EAPushFalse
            ActionNewEquals
          label2:
            ActionLogicalNot
            ActionBranchIfTrue label3
            EAPushConstant "_fadeIn"
            EAPushOne
            EAPushValueOfVar "upperSidebarLayer"
            EACallNamedMethodPop "gotoAndPlay"
          label3:
            EAPushConstant "hideMainCount"
            EAPushValueOfVar "hideMainCount"
            ActionDecrement
            ActionSetRegister 0
            ActionSetVariable
            EAPushRegister 0
            EAPushZero
            ActionNewEquals
            ActionLogicalNot
            ActionBranchIfTrue label4
            EAPushValueOfVar "main"
            EAPushConstant "_visible"
            EAPushTrue
            ActionSetMember
          label4:
          end
          function FadeOut()
            ActionGotoLabel "_fadeOut"
            ActionPlay
            EAPushValueOfVar "letterBoxVisible"
            EAPushFalse
            ActionNewEquals
            ActionDup
            ActionBranchIfTrue label5
            ActionPop
            EAPushValueOfVar "showRadarDuringLetterBox"
            EAPushFalse
            ActionNewEquals
          label5:
            ActionLogicalNot
            ActionBranchIfTrue label6
            EAPushConstant "_fadeOut"
            EAPushOne
            EAPushValueOfVar "upperSidebarLayer"
            EACallNamedMethodPop "gotoAndPlay"
          label6:
          end
          function HideShroud()
            EAPushConstant "_fade"
            EAPushOne
            EAPushValueOfVar "shroud"
            EACallNamedMethodPop "gotoAndPlay"
          end
          function GetInputShield()
            EAPushValueOfVar "inputShield"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetHelpBox()
            EAPushValueOfVar "main"
            EAGetNamedMember "helpBox"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetSelectionFeedbackSurface()
            EAPushValueOfVar "selectionFeedbackSurface"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetRadar()
            EAPushValueOfVar "upperSidebarLayer"
            EAGetNamedMember "upperSidebar"
            EAGetNamedMember "radar"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetMainCommandBar()
            EAPushValueOfVar "upperSidebarLayer"
            EAGetNamedMember "upperSidebar"
            EAGetNamedMember "mainCommandBar"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetSelectionDetailsPanel()
            EAPushValueOfVar "main"
            EAGetNamedMember "lowerSidebar"
            EAGetNamedMember "selectionDetails"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetResourceDisplay()
            EAPushValueOfVar "upperSidebarLayer"
            EAGetNamedMember "upperSidebar"
            EAGetNamedMember "resourceDisplay"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetCommandModeBar()
            EAPushValueOfVar "upperSidebarLayer"
            EAGetNamedMember "upperSidebar"
            EAGetNamedMember "commandModeBar"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetEnergyMeter()
            EAPushValueOfVar "upperSidebarLayer"
            EAGetNamedMember "upperSidebar"
            EAGetNamedMember "energyMeter"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetPlayerPowersBar()
            EAPushValueOfVar "main"
            EAGetNamedMember "playerPowersBar"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetSpecialPowerTimerDisplay()
            EAPushValueOfVar "main"
            EAGetNamedMember "specialPowerTimerDisplay"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetDialogStage()
            EAPushValueOfVar "dialogStage"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetCutSceneStage()
            EAPushValueOfVar "cutSceneStage"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetObjectiveIndicatorStage()
            EAPushValueOfVar "main"
            EAGetNamedMember "objectiveIndicatorStage"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetFloatingTextSurface()
            EAPushValueOfVar "floatingTextSurface"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetMessageSurface()
            EAPushValueOfVar "main"
            EAGetNamedMember "messageSurface"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetTimerSurface()
            EAPushValueOfVar "main"
            EAGetNamedMember "timerSurface"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetPopUpMetaStage()
            EAPushValueOfVar "main"
            EAGetNamedMember "popUpMetaStage"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetObserverControlPanel()
            EAPushValueOfVar "main"
            EAGetNamedMember "observerControl"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetTelestratorControlPanel()
            EAPushValueOfVar "main"
            EAGetNamedMember "telestratorControl"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetReplayControlPanel()
            EAPushValueOfVar "main"
            EAGetNamedMember "replayControl"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetVoiceChatControlPanel()
            EAPushValueOfVar "main"
            EAGetNamedMember "voiceChatControl"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetTickerPanel()
            EAPushValueOfVar "main"
            EAGetNamedMember "ticker"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetTelestratorSurface()
            EAPushValueOfVar "main"
            EAGetNamedMember "telestratorSurface"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetSubtitlePanelSurface()
            EAPushValueOfVar "subtitlePanelSurface"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetCoOpAIOrderPanel()
            EAPushValueOfVar "main"
            EAGetNamedMember "coOpAIOrderPanel"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetBeaconStage()
            EAPushValueOfVar "beaconStage"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetFadeSurface()
            EAPushValueOfVar "fadeSurface"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetDrawableOverlayStage()
            EAPushValueOfVar "drawableOverlayStage"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function GetPlayerExperiencePanel()
            EAPushValueOfVar "main"
            EAGetNamedMember "expPanel"
            EAPushOne
            EAPushValueOfVar "Pointer"
            EAPushConstant "encode"
            ActionCallMethod
            ActionReturn
          end
          function SetDisplayRegion(flags:PreloadRoot|SupressSuper|SupressArguments|SupressThis, regs:17, reg15:topArg, reg13:leftArg, reg16:bottomArg, reg14:rightArg, )
            EAPushRegister 15
            ActionToNumber
            ActionSetRegister 4
            ActionPop
            EAPushRegister 13
            ActionToNumber
            ActionSetRegister 5
            ActionPop
            EAPushRegister 16
            ActionToNumber
            ActionSetRegister 6
            ActionPop
            EAPushRegister 14
            ActionToNumber
            ActionSetRegister 7
            ActionPop
            EAPushRegister 7
            EAPushRegister 5
            ActionSubtract
            ActionSetRegister 11
            ActionPop
            EAPushRegister 6
            EAPushRegister 4
            ActionSubtract
            ActionSetRegister 12
            ActionPop
            EAPushRegister 5
            EAPushRegister 7
            ActionNewAdd
            EAPushFloat 0.500000
            ActionMultiply
            ActionSetRegister 9
            ActionPop
            EAPushRegister 4
            EAPushRegister 6
            ActionNewAdd
            EAPushFloat 0.500000
            ActionMultiply
            ActionSetRegister 8
            ActionPop
            EAPushRegister 1
            EAPushConstant "displayLeft"
            EAPushRegister 5
            ActionSetMember
            EAPushRegister 1
            EAPushConstant "displayTop"
            EAPushRegister 4
            ActionSetMember
            EAPushRegister 1
            EAPushConstant "displayWidth"
            EAPushRegister 11
            ActionSetMember
            EAPushRegister 1
            EAPushConstant "displayHeight"
            EAPushRegister 12
            ActionSetMember
            EAPushZero
            ActionSetRegister 3
            ActionPop
          label8:
            EAPushRegister 3
            EAPushValueOfVar "leftAnchoredClips"
            EAGetNamedMember "length"
            ActionNewLessThan
            ActionLogicalNot
            ActionBranchIfTrue label7
            EAPushValueOfVar "leftAnchoredClips"
            EAPushRegister 3
            ActionGetMember
            ActionSetRegister 2
            ActionPop
            EAPushRegister 2
            EAPushConstant "_x"
            EAPushRegister 5
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalX"
            ActionCallFunction
            EAPushValueOfVar "leftMargins"
            EAPushRegister 3
            ActionGetMember
            ActionNewAdd
            ActionSetMember
            EAPushRegister 3
            ActionIncrement
            ActionSetRegister 3
            ActionPop
            ActionBranchAlways label8
          label7:
            EAPushZero
            ActionSetRegister 3
            ActionPop
          label10:
            EAPushRegister 3
            EAPushValueOfVar "rightAnchoredClips"
            EAGetNamedMember "length"
            ActionNewLessThan
            ActionLogicalNot
            ActionBranchIfTrue label9
            EAPushValueOfVar "rightAnchoredClips"
            EAPushRegister 3
            ActionGetMember
            ActionSetRegister 2
            ActionPop
            EAPushRegister 2
            EAPushConstant "_x"
            EAPushRegister 7
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalX"
            ActionCallFunction
            EAPushValueOfVar "rightMargins"
            EAPushRegister 3
            ActionGetMember
            ActionSubtract
            ActionSetMember
            EAPushRegister 3
            ActionIncrement
            ActionSetRegister 3
            ActionPop
            ActionBranchAlways label10
          label9:
            EAPushZero
            ActionSetRegister 3
            ActionPop
          label12:
            EAPushRegister 3
            EAPushValueOfVar "topAnchoredClips"
            EAGetNamedMember "length"
            ActionNewLessThan
            ActionLogicalNot
            ActionBranchIfTrue label11
            EAPushValueOfVar "topAnchoredClips"
            EAPushRegister 3
            ActionGetMember
            ActionSetRegister 2
            ActionPop
            EAPushRegister 2
            EAPushConstant "_y"
            EAPushRegister 4
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalY"
            ActionCallFunction
            EAPushValueOfVar "topMargins"
            EAPushRegister 3
            ActionGetMember
            ActionNewAdd
            ActionSetMember
            EAPushRegister 3
            ActionIncrement
            ActionSetRegister 3
            ActionPop
            ActionBranchAlways label12
          label11:
            EAPushZero
            ActionSetRegister 3
            ActionPop
          label14:
            EAPushRegister 3
            EAPushValueOfVar "bottomAnchoredClips"
            EAGetNamedMember "length"
            ActionNewLessThan
            ActionLogicalNot
            ActionBranchIfTrue label13
            EAPushValueOfVar "bottomAnchoredClips"
            EAPushRegister 3
            ActionGetMember
            ActionSetRegister 2
            ActionPop
            EAPushRegister 2
            EAPushConstant "_y"
            EAPushRegister 6
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalY"
            ActionCallFunction
            EAPushValueOfVar "bottomMargins"
            EAPushRegister 3
            ActionGetMember
            ActionSubtract
            ActionSetMember
            EAPushRegister 3
            ActionIncrement
            ActionSetRegister 3
            ActionPop
            ActionBranchAlways label14
          label13:
            EAPushZero
            ActionSetRegister 3
            ActionPop
          label16:
            EAPushRegister 3
            EAPushValueOfVar "centerAnchoredClips"
            EAGetNamedMember "length"
            ActionNewLessThan
            ActionLogicalNot
            ActionBranchIfTrue label15
            EAPushValueOfVar "centerAnchoredClips"
            EAPushRegister 3
            ActionGetMember
            ActionSetRegister 2
            ActionPop
            EAPushRegister 2
            EAPushConstant "_x"
            EAPushRegister 9
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalX"
            ActionCallFunction
            EAPushValueOfVar "centerOffsets"
            EAPushRegister 3
            ActionGetMember
            EAGetNamedMember "x"
            ActionNewAdd
            ActionSetMember
            EAPushRegister 2
            EAPushConstant "_y"
            EAPushRegister 8
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalY"
            ActionCallFunction
            EAPushValueOfVar "centerOffsets"
            EAPushRegister 3
            ActionGetMember
            EAGetNamedMember "y"
            ActionNewAdd
            ActionSetMember
            EAPushRegister 3
            ActionIncrement
            ActionSetRegister 3
            ActionPop
            ActionBranchAlways label16
          label15:
            EAPushZero
            ActionSetRegister 3
            ActionPop
          label18:
            EAPushRegister 3
            EAPushValueOfVar "fullScreenClips"
            EAGetNamedMember "length"
            ActionNewLessThan
            ActionLogicalNot
            ActionBranchIfTrue label17
            EAPushValueOfVar "fullScreenClips"
            EAPushRegister 3
            ActionGetMember
            ActionSetRegister 2
            ActionPop
            EAPushRegister 2
            EAPushConstant "_x"
            EAPushRegister 5
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalX"
            ActionCallFunction
            ActionSetMember
            EAPushRegister 2
            EAPushConstant "_width"
            EAPushRegister 7
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalX"
            ActionCallFunction
            EAPushRegister 2
            EAGetNamedMember "_x"
            ActionSubtract
            ActionSetMember
            EAPushRegister 2
            EAPushConstant "_y"
            EAPushRegister 4
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalY"
            ActionCallFunction
            ActionSetMember
            EAPushRegister 2
            EAPushConstant "_height"
            EAPushRegister 6
            EAPushRegister 2
            EAGetNamedMember "_parent"
            EAPushByte 2
            EAPushConstant "GlobalToLocalY"
            ActionCallFunction
            EAPushRegister 2
            EAGetNamedMember "_y"
            ActionSubtract
            ActionSetMember
            EAPushRegister 3
            ActionIncrement
            ActionSetRegister 3
            ActionPop
            ActionBranchAlways label18
          label17:
            EAPushByte 5
            ActionSetRegister 10
            ActionPop
            EAPushValueOfVar "inputShield"
            EAPushConstant "_x"
            EAPushRegister 5
            EAPushRegister 10
            ActionSubtract
            ActionSetMember
            EAPushValueOfVar "inputShield"
            EAPushConstant "_width"
            EAPushRegister 11
            EAPushRegister 10
            EAPushByte 2
            ActionMultiply
            ActionNewAdd
            ActionSetMember
            EAPushValueOfVar "inputShield"
            EAPushConstant "_y"
            EAPushRegister 4
            EAPushRegister 10
            ActionSubtract
            ActionSetMember
            EAPushValueOfVar "inputShield"
            EAPushConstant "_height"
            EAPushRegister 12
            EAPushRegister 10
            EAPushByte 2
            ActionMultiply
            ActionNewAdd
            ActionSetMember
          end
          function SetLetterBoxVisibility(flags:SupressSuper|SupressArguments|SupressThis, regs:5, reg3:visArg, reg4:showRadarArg, )
            EAPushRegister 3
            ActionToNumber
            EAPushZero
            ActionNewEquals
            ActionLogicalNot
            ActionSetRegister 2
            ActionPop
            EAPushRegister 4
            ActionToNumber
            EAPushZero
            ActionNewEquals
            ActionLogicalNot
            ActionSetRegister 1
            ActionPop
            EAPushRegister 2
            ActionLogicalNot
            ActionBranchIfTrue label19
            EAPushValueOfVar "letterBoxVisible"
            ActionLogicalNot
            ActionLogicalNot
            ActionBranchIfTrue label20
            EAPushConstant "letterBoxVisible"
            EAPushTrue
            ActionSetVariable
            EAPushConstant "_fadeIn"
            EAPushOne
            EAPushValueOfVar "letterBoxLayer"
            EACallNamedMethodPop "gotoAndPlay"
          label20:
            EAPushConstant "showRadarDuringLetterBox="
            EAPushValueOfVar "showRadarDuringLetterBox"
            ActionToString
            ActionNewAdd
            ActionTrace
            EAPushConstant "showRadar="
            EAPushRegister 1
            ActionToString
            ActionNewAdd
            ActionTrace
            EAPushValueOfVar "showRadarDuringLetterBox"
            ActionLogicalNot
            ActionDup
            ActionLogicalNot
            ActionBranchIfTrue label21
            ActionPop
            EAPushRegister 1
          label21:
            ActionLogicalNot
            ActionBranchIfTrue label22
            EAPushConstant "fading in radar"
            ActionTrace
            EAPushConstant "_fadeIn"
            EAPushOne
            EAPushValueOfVar "upperSidebarLayer"
            EACallNamedMethodPop "gotoAndPlay"
            ActionBranchAlways label23
          label22:
            EAPushValueOfVar "showRadarDuringLetterBox"
            ActionDup
            ActionLogicalNot
            ActionBranchIfTrue label24
            ActionPop
            EAPushRegister 1
            ActionLogicalNot
          label24:
            ActionLogicalNot
            ActionBranchIfTrue label23
            EAPushConstant "fading out radar"
            ActionTrace
            EAPushConstant "_fadeOut"
            EAPushOne
            EAPushValueOfVar "upperSidebarLayer"
            EACallNamedMethodPop "gotoAndPlay"
          label23:
            EAPushConstant "showRadarDuringLetterBox"
            EAPushRegister 1
            ActionSetVariable
            ActionBranchAlways label25
          label19:
            EAPushValueOfVar "letterBoxVisible"
            ActionLogicalNot
            ActionBranchIfTrue label25
            EAPushConstant "letterBoxVisible"
            EAPushFalse
            ActionSetVariable
            EAPushConstant "_fadeOut"
            EAPushOne
            EAPushValueOfVar "letterBoxLayer"
            EACallNamedMethodPop "gotoAndPlay"
          label25:
          end
          function SetCurrentFaction(flags:PreloadRoot|SupressSuper|SupressArguments|SupressThis, regs:5, reg3:faction, )
            EAPushRegister 3
            EAPushRegister 1
            EAGetNamedMember "currentFaction"
            ActionNewEquals
            ActionLogicalNot
            ActionLogicalNot
            ActionBranchIfTrue label26
            EAPushRegister 1
            EAPushConstant "currentFaction"
            EAPushRegister 3
            ActionSetMember
            EAPushRegister 1
            EAGetNamedMember "factionObserverMap"
            ActionEnum2
          label27:
            ActionSetRegister 0
            EAPushNull
            ActionNewEquals
            ActionBranchIfTrue label26
            EAPushRegister 0
            ActionSetRegister 4
            ActionPop
            EAPushRegister 1
            EAGetNamedMember "factionObserverMap"
            EAPushRegister 4
            ActionGetMember
            ActionSetRegister 2
            ActionPop
            EAPushRegister 3
            EAPushOne
            EAPushRegister 2
            EACallNamedMethodPop "OnCurrentFactionChanged"
            ActionBranchAlways label27
          label26:
          end
          function GlobalToLocalX(flags:SupressSuper|SupressArguments|SupressThis, regs:7, reg5:clip, reg6:x, )
            EAPushRegister 5
            EAGetNamedMember "_root"
            ActionSetRegister 4
            ActionPop
            EAPushZero
            ActionSetRegister 2
            ActionPop
            EAPushOne
            ActionSetRegister 3
            ActionPop
            EAPushConstant "ancestor"
            EAPushRegister 5
            ActionSetVariable
          label29:
            EAPushValueOfVar "ancestor"
            EAPushRegister 4
            ActionNewEquals
            ActionLogicalNot
            ActionLogicalNot
            ActionBranchIfTrue label28
            EAPushValueOfVar "ancestor"
            EAGetNamedMember "_xscale"
            EAPushFloat 0.010000
            ActionMultiply
            ActionSetRegister 1
            ActionPop
            EAPushRegister 2
            EAPushRegister 1
            ActionMultiply
            ActionSetRegister 2
            ActionPop
            EAPushRegister 2
            EAPushValueOfVar "ancestor"
            EAGetNamedMember "_x"
            ActionSubtract
            ActionSetRegister 2
            ActionPop
            EAPushRegister 3
            EAPushRegister 1
            ActionDivide
            ActionSetRegister 3
            ActionPop
            EAPushConstant "ancestor"
            EAPushValueOfVar "ancestor"
            EAGetNamedMember "_parent"
            ActionSetVariable
            ActionBranchAlways label29
          label28:
            EAPushRegister 6
            EAPushRegister 2
            ActionNewAdd
            EAPushRegister 3
            ActionMultiply
            ActionReturn
          end
          function GlobalToLocalY(flags:SupressSuper|SupressArguments|SupressThis, regs:7, reg5:clip, reg6:y, )
            EAPushRegister 5
            EAGetNamedMember "_root"
            ActionSetRegister 4
            ActionPop
            EAPushZero
            ActionSetRegister 2
            ActionPop
            EAPushOne
            ActionSetRegister 3
            ActionPop
            EAPushConstant "ancestor"
            EAPushRegister 5
            ActionSetVariable
          label31:
            EAPushValueOfVar "ancestor"
            EAPushRegister 4
            ActionNewEquals
            ActionLogicalNot
            ActionLogicalNot
            ActionBranchIfTrue label30
            EAPushValueOfVar "ancestor"
            EAGetNamedMember "_yscale"
            EAPushFloat 0.010000
            ActionMultiply
            ActionSetRegister 1
            ActionPop
            EAPushRegister 2
            EAPushRegister 1
            ActionMultiply
            ActionSetRegister 2
            ActionPop
            EAPushRegister 2
            EAPushValueOfVar "ancestor"
            EAGetNamedMember "_y"
            ActionSubtract
            ActionSetRegister 2
            ActionPop
            EAPushRegister 3
            EAPushRegister 1
            ActionDivide
            ActionSetRegister 3
            ActionPop
            EAPushConstant "ancestor"
            EAPushValueOfVar "ancestor"
            EAGetNamedMember "_parent"
            ActionSetVariable
            ActionBranchAlways label31
          label30:
            EAPushRegister 6
            EAPushRegister 2
            ActionNewAdd
            EAPushRegister 3
            ActionMultiply
            ActionReturn
          end
          function onUnloading()
            EAPushConstant "TacticalHUD.swf onUnloading()"
            ActionTrace
            EAPushZero
            EAPushValueOfVar "gadgetFlashStage"
            EACallNamedMethodPop "onUnloading"
          end
          function onUnload()
            EAPushConstant "TacticalHUD.swf onUnload()"
            ActionTrace
            EAPushConstant "Hide"
            ActionDelete2
            ActionPop
            EAPushConstant "Show"
            ActionDelete2
            ActionPop
            EAPushConstant "FadeIn"
            ActionDelete2
            ActionPop
            EAPushConstant "FadeOut"
            ActionDelete2
            ActionPop
            EAPushConstant "HideShroud"
            ActionDelete2
            ActionPop
            EAPushConstant "GetInputShield"
            ActionDelete2
            ActionPop
            EAPushConstant "GetHelpBox"
            ActionDelete2
            ActionPop
            EAPushConstant "GetSelectionFeedbackSurface"
            ActionDelete2
            ActionPop
            EAPushConstant "GetRadar"
            ActionDelete2
            ActionPop
            EAPushConstant "GetMainCommandBar"
            ActionDelete2
            ActionPop
            EAPushConstant "GetSelectionDetailsPanel"
            ActionDelete2
            ActionPop
            EAPushConstant "GetResourceDisplay"
            ActionDelete2
            ActionPop
            EAPushConstant "GetCommandModeBar"
            ActionDelete2
            ActionPop
            EAPushConstant "GetEnergyMeter"
            ActionDelete2
            ActionPop
            EAPushConstant "GetPlayerPowerBar"
            ActionDelete2
            ActionPop
            EAPushConstant "GetPlayerPowerTimerDisplay"
            ActionDelete2
            ActionPop
            EAPushConstant "GetDialogStage"
            ActionDelete2
            ActionPop
            EAPushConstant "GetCutSceneStage"
            ActionDelete2
            ActionPop
            EAPushConstant "GetObjectiveIndicatorStage"
            ActionDelete2
            ActionPop
            EAPushConstant "GetFloatingTextSurface"
            ActionDelete2
            ActionPop
            EAPushConstant "GetMessageSurface"
            ActionDelete2
            ActionPop
            EAPushConstant "GetTimerSurface"
            ActionDelete2
            ActionPop
            EAPushConstant "GetPopUpMetaStage"
            ActionDelete2
            ActionPop
            EAPushConstant "GetObserverControlPanel"
            ActionDelete2
            ActionPop
            EAPushConstant "GetTelestratorControlPanel"
            ActionDelete2
            ActionPop
            EAPushConstant "GetReplayControlPanel"
            ActionDelete2
            ActionPop
            EAPushConstant "GetVoiceChatControlPanel"
            ActionDelete2
            ActionPop
            EAPushConstant "GetTickerPanel"
            ActionDelete2
            ActionPop
            EAPushConstant "GetTelestratorSurface"
            ActionDelete2
            ActionPop
            EAPushConstant "GetSubtitlePanelSurface"
            ActionDelete2
            ActionPop
            EAPushConstant "GetCoOpAIOrderPanel"
            ActionDelete2
            ActionPop
            EAPushConstant "GetBeaconStage"
            ActionDelete2
            ActionPop
            EAPushConstant "GetDrawableOverlayStage"
            ActionDelete2
            ActionPop
            EAPushConstant "GetPlayerExperiencePanel"
            ActionDelete2
            ActionPop
            EAPushConstant "SetDisplayRegion"
            ActionDelete2
            ActionPop
            EAPushConstant "SetLetterBoxVisibility"
            ActionDelete2
            ActionPop
            EAPushConstant "SetCurrentFaction"
            ActionDelete2
            ActionPop
            EAPushConstant "GlobalToLocalX"
            ActionDelete2
            ActionPop
            EAPushConstant "GlobalToLocalY"
            ActionDelete2
            ActionPop
            EAPushConstant "onUnloading"
            ActionDelete2
            ActionPop
            EAPushConstant "onUnload"
            ActionDelete2
            ActionPop
          end
          EAPushValueOfVar "initialized"
          ActionLogicalNot
          ActionLogicalNot
          ActionBranchIfTrue label32
          EAPushThis
          EAPushOne
          EAPushValueOfVar "_parent"
          EACallNamedMethodPop "OnContentLoaded"
          EAPushConstant "TacticalHUDBeaconStage.swf"
          EAPushOne
          EAPushValueOfVar "beaconStage"
          EACallNamedMethodPop "loadMovie"
          EAPushConstant "ig_DrawableOverlayStage.swf"
          EAPushOne
          EAPushValueOfVar "drawableOverlayStage"
          EACallNamedMethodPop "loadMovie"
          EAPushConstant "igm_gadgetFlashStage.swf"
          EAPushOne
          EAPushValueOfVar "gadgetFlashStage"
          EACallNamedMethodPop "loadMovie"
          EAPushConstant "hideMainCount"
          EAPushOne
          ActionSetVariable
          EAPushValueOfVar "main"
          EAPushConstant "_visible"
          EAPushFalse
          ActionSetMember
          EAPushConstant "letterBoxVisible"
          EAPushFalse
          ActionSetVariable
          EAPushConstant "showRadarDuringLetterBox"
          EAPushFalse
          ActionSetVariable
          EAPushConstant "leftAnchoredClips"
          EAPushValueOfVar "watermark"
          EAPushValueOfVar "main"
          EAGetNamedMember "expPanel"
          EAPushValueOfVar "main"
          EAGetNamedMember "coOpAIOrderPanel"
          EAPushValueOfVar "main"
          EAGetNamedMember "ticker"
          EAPushValueOfVar "main"
          EAGetNamedMember "specialPowerTimerDisplay"
          EAPushValueOfVar "main"
          EAGetNamedMember "playerPowersBar"
          EAPushValueOfVar "main"
          EAGetNamedMember "messageSurface"
          EAPushValueOfVar "main"
          EAGetNamedMember "timerSurface"
          EAPushByte 8
          ActionInitArray
          ActionSetVariable
          EAPushConstant "rightAnchoredClips"
          EAPushValueOfVar "main"
          EAGetNamedMember "lowerSidebar"
          EAPushValueOfVar "upperSidebarLayer"
          EAPushValueOfVar "main"
          EAGetNamedMember "voiceChatControl"
          EAPushValueOfVar "main"
          EAGetNamedMember "observerControl"
          EAPushValueOfVar "main"
          EAGetNamedMember "telestratorControl"
          EAPushValueOfVar "main"
          EAGetNamedMember "replayControl"
          EAPushByte 6
          ActionInitArray
          ActionSetVariable
          EAPushConstant "topAnchoredClips"
          EAPushValueOfVar "upperSidebarLayer"
          EAPushValueOfVar "main"
          EAGetNamedMember "coOpAIOrderPanel"
          EAPushValueOfVar "main"
          EAGetNamedMember "voiceChatControl"
          EAPushValueOfVar "main"
          EAGetNamedMember "observerControl"
          EAPushValueOfVar "main"
          EAGetNamedMember "telestratorControl"
          EAPushValueOfVar "main"
          EAGetNamedMember "replayControl"
          EAPushValueOfVar "main"
          EAGetNamedMember "playerPowersBar"
          EAPushValueOfVar "main"
          EAGetNamedMember "messageSurface"
          EAPushValueOfVar "main"
          EAGetNamedMember "timerSurface"
          EAPushByte 9
          ActionInitArray
          ActionSetVariable
          EAPushConstant "bottomAnchoredClips"
          EAPushValueOfVar "watermark"
          EAPushValueOfVar "subtitlePanelSurface"
          EAPushValueOfVar "main"
          EAGetNamedMember "specialPowerTimerDisplay"
          EAPushValueOfVar "main"
          EAGetNamedMember "expPanel"
          EAPushValueOfVar "main"
          EAGetNamedMember "lowerSidebar"
          EAPushValueOfVar "main"
          EAGetNamedMember "ticker"
          EAPushByte 6
          ActionInitArray
          ActionSetVariable
          EAPushConstant "centerAnchoredClips"
          EAPushValueOfVar "main"
          EAGetNamedMember "objectiveIndicatorStage"
          EAPushValueOfVar "main"
          EAGetNamedMember "popUpMetaStage"
          EAPushValueOfVar "cutSceneStage"
          EAPushValueOfVar "dialogStage"
          EAPushByte 4
          ActionInitArray
          ActionSetVariable
          EAPushConstant "fullScreenClips"
          EAPushValueOfVar "fadeSurface"
          EAPushValueOfVar "floatingTextSurface"
          EAPushValueOfVar "selectionFeedbackSurface"
          EAPushValueOfVar "main"
          EAGetNamedMember "telestratorSurface"
          EAPushValueOfVar "letterBoxLayer"
          EAPushValueOfVar "shroud"
          EAPushByte 6
          ActionInitArray
          ActionSetVariable
          EAPushConstant "leftMargins"
          EAPushValueOfVar "leftAnchoredClips"
          EAGetNamedMember "length"
          EAPushOne
          EAPushConstant "Array"
          ActionNew
          ActionSetVariable
          EAPushConstant "i"
          EAPushZero
          ActionDefineLocal
          label34:
          EAPushValueOfVar "i"
          EAPushValueOfVar "leftAnchoredClips"
          EAGetNamedMember "length"
          ActionNewLessThan
          ActionLogicalNot
          ActionBranchIfTrue label33
          EAPushConstant "clip"
          EAPushValueOfVar "leftAnchoredClips"
          EAPushValueOfVar "i"
          ActionGetMember
          ActionDefineLocal
          EAPushValueOfVar "leftMargins"
          EAPushValueOfVar "i"
          EAPushValueOfVar "clip"
          EAGetNamedMember "_x"
          EAPushZero
          EAPushValueOfVar "clip"
          EAGetNamedMember "_parent"
          EAPushByte 2
          EAPushConstant "GlobalToLocalX"
          ActionCallFunction
          ActionSubtract
          ActionSetMember
          EAPushConstant "i"
          EAPushValueOfVar "i"
          ActionIncrement
          ActionSetVariable
          ActionBranchAlways label34
          label33:
          EAPushConstant "rightMargins"
          EAPushValueOfVar "rightAnchoredClips"
          EAGetNamedMember "length"
          EAPushOne
          EAPushConstant "Array"
          ActionNew
          ActionSetVariable
          EAPushConstant "i"
          EAPushZero
          ActionDefineLocal
          label36:
          EAPushValueOfVar "i"
          EAPushValueOfVar "rightAnchoredClips"
          EAGetNamedMember "length"
          ActionNewLessThan
          ActionLogicalNot
          ActionBranchIfTrue label35
          EAPushConstant "clip"
          EAPushValueOfVar "rightAnchoredClips"
          EAPushValueOfVar "i"
          ActionGetMember
          ActionDefineLocal
          EAPushValueOfVar "rightMargins"
          EAPushValueOfVar "i"
          EAPushFloat 1365.300049
          EAPushValueOfVar "clip"
          EAGetNamedMember "_parent"
          EAPushByte 2
          EAPushConstant "GlobalToLocalX"
          ActionCallFunction
          EAPushValueOfVar "clip"
          EAGetNamedMember "_x"
          ActionSubtract
          ActionSetMember
          EAPushConstant "i"
          EAPushValueOfVar "i"
          ActionIncrement
          ActionSetVariable
          ActionBranchAlways label36
          label35:
          EAPushConstant "topMargins"
          EAPushValueOfVar "topAnchoredClips"
          EAGetNamedMember "length"
          EAPushOne
          EAPushConstant "Array"
          ActionNew
          ActionSetVariable
          EAPushConstant "i"
          EAPushZero
          ActionDefineLocal
          label38:
          EAPushValueOfVar "i"
          EAPushValueOfVar "topAnchoredClips"
          EAGetNamedMember "length"
          ActionNewLessThan
          ActionLogicalNot
          ActionBranchIfTrue label37
          EAPushConstant "clip"
          EAPushValueOfVar "topAnchoredClips"
          EAPushValueOfVar "i"
          ActionGetMember
          ActionDefineLocal
          EAPushValueOfVar "topMargins"
          EAPushValueOfVar "i"
          EAPushValueOfVar "clip"
          EAGetNamedMember "_y"
          EAPushZero
          EAPushValueOfVar "clip"
          EAGetNamedMember "_parent"
          EAPushByte 2
          EAPushConstant "GlobalToLocalY"
          ActionCallFunction
          ActionSubtract
          ActionSetMember
          EAPushConstant "i"
          EAPushValueOfVar "i"
          ActionIncrement
          ActionSetVariable
          ActionBranchAlways label38
          label37:
          EAPushConstant "bottomMargins"
          EAPushValueOfVar "bottomAnchoredClips"
          EAGetNamedMember "length"
          EAPushOne
          EAPushConstant "Array"
          ActionNew
          ActionSetVariable
          EAPushConstant "i"
          EAPushZero
          ActionDefineLocal
          label40:
          EAPushValueOfVar "i"
          EAPushValueOfVar "bottomAnchoredClips"
          EAGetNamedMember "length"
          ActionNewLessThan
          ActionLogicalNot
          ActionBranchIfTrue label39
          EAPushConstant "clip"
          EAPushValueOfVar "bottomAnchoredClips"
          EAPushValueOfVar "i"
          ActionGetMember
          ActionDefineLocal
          EAPushValueOfVar "bottomMargins"
          EAPushValueOfVar "i"
          EAPushShort 768
          EAPushValueOfVar "clip"
          EAGetNamedMember "_parent"
          EAPushByte 2
          EAPushConstant "GlobalToLocalY"
          ActionCallFunction
          EAPushValueOfVar "clip"
          EAGetNamedMember "_y"
          ActionSubtract
          ActionSetMember
          EAPushConstant "i"
          EAPushValueOfVar "i"
          ActionIncrement
          ActionSetVariable
          ActionBranchAlways label40
          label39:
          EAPushConstant "centerOffsets"
          EAPushValueOfVar "centerAnchoredClips"
          EAGetNamedMember "length"
          EAPushOne
          EAPushConstant "Array"
          ActionNew
          ActionSetVariable
          EAPushConstant "i"
          EAPushZero
          ActionDefineLocal
          label42:
          EAPushValueOfVar "i"
          EAPushValueOfVar "centerAnchoredClips"
          EAGetNamedMember "length"
          ActionNewLessThan
          ActionLogicalNot
          ActionBranchIfTrue label41
          EAPushConstant "clip"
          EAPushValueOfVar "centerAnchoredClips"
          EAPushValueOfVar "i"
          ActionGetMember
          ActionDefineLocal
          EAPushValueOfVar "centerOffsets"
          EAPushValueOfVar "i"
          EAPushZero
          EAPushConstant "Object"
          ActionNew
          ActionSetMember
          EAPushValueOfVar "centerOffsets"
          EAPushValueOfVar "i"
          ActionGetMember
          EAPushConstant "x"
          EAPushValueOfVar "clip"
          EAGetNamedMember "_x"
          EAPushFloat 682.650024
          EAPushValueOfVar "clip"
          EAGetNamedMember "_parent"
          EAPushByte 2
          EAPushConstant "GlobalToLocalX"
          ActionCallFunction
          ActionSubtract
          ActionSetMember
          EAPushValueOfVar "centerOffsets"
          EAPushValueOfVar "i"
          ActionGetMember
          EAPushConstant "y"
          EAPushValueOfVar "clip"
          EAGetNamedMember "_y"
          EAPushShort 384
          EAPushValueOfVar "clip"
          EAGetNamedMember "_parent"
          EAPushByte 2
          EAPushConstant "GlobalToLocalY"
          ActionCallFunction
          ActionSubtract
          ActionSetMember
          EAPushConstant "i"
          EAPushValueOfVar "i"
          ActionIncrement
          ActionSetVariable
          ActionBranchAlways label42
          label41:
          EAPushValueOfVar "_root"
          EAPushConstant "displayLeft"
          EAPushZero
          ActionSetMember
          EAPushValueOfVar "_root"
          EAPushConstant "displayTop"
          EAPushZero
          ActionSetMember
          EAPushValueOfVar "_root"
          EAPushConstant "displayWidth"
          EAPushFloat 1365.300049
          ActionSetMember
          EAPushValueOfVar "_root"
          EAPushConstant "displayHeight"
          EAPushShort 768
          ActionSetMember
          EAPushConstant "initialized"
          EAPushTrue
          ActionSetVariable
          EAPushConstant "FSCommand:"
          EAPushConstant "OnInitialized"
          EAPushThis
          EAPushByte 2
          EAPushConstant "qualifyName"
          ActionCallFunction
          ActionStringConcat
          EAPushConstant ""
          ActionGetURL2
          EAPushValueOfVar "extern"
          EAGetNamedMember "InGame"
          ActionLogicalNot
          ActionLogicalNot
          ActionBranchIfTrue label32
          EAPushValueOfVar "shroud"
          EAPushConstant "_visible"
          EAPushFalse
          ActionSetMember
          EAPushShort 1024
          EAPushShort 768
          EAPushZero
          EAPushZero
          EAPushByte 4
          EACallNamedFunctionPop "SetDisplayRegion"
          EAPushConstant "Soviet"
          EAPushOne
          EACallNamedFunctionPop "SetCurrentFaction"
          EAPushZero
          EACallNamedFunctionPop "FadeIn"
          label32:
          ActionEnd
        ]]></action>
        <action><![CDATA[
          ActionStop
          ActionEnd
        ]]></action>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="1" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="drawableOverlayStage"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="3" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="beaconStage"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="5" character="4" rotm00="13.652878" rotm01="0.000000" rotm10="0.000000" rotm11="7.679993" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="floatingTextSurface"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="7" character="4" rotm00="13.652878" rotm01="0.000000" rotm10="0.000000" rotm11="7.679993" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="selectionFeedbackSurface"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasColorTransform|HasName" depth="9" character="7" rotm00="0.773483" rotm01="0.000000" rotm10="0.000000" rotm11="0.773605" tx="130.000000" ty="710.700012" red="255" green="255" blue="255" alpha="191" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="watermark"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasColorTransform|HasName" depth="11" character="16" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="main"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="43" character="18" rotm00="1.333282" rotm01="0.000000" rotm10="0.000000" rotm11="1.000015" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="letterBoxLayer"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="45" character="45" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="1093.099976" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="upperSidebarLayer"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="47" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="gadgetFlashStage"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasColorTransform|HasName" depth="49" character="46" rotm00="13.753189" rotm01="0.000000" rotm10="0.000000" rotm11="7.780014" tx="-5.000000" ty="-5.000000" red="255" green="255" blue="255" alpha="25" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="inputShield"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="51" character="47" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="170.699997" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="cutSceneStage"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="53" character="48" rotm00="13.652939" rotm01="0.000000" rotm10="0.000000" rotm11="7.679993" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="fadeSurface"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="55" character="47" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="170.699997" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="dialogStage"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="57" character="51" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="386.899994" ty="682.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="subtitlePanelSurface"/>
        </placeobject>
        <placeobject flags="HasCharacter|HasMatrix|HasName" depth="61" character="52" rotm00="13.653000" rotm01="0.000000" rotm10="0.000000" rotm11="7.679993" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
          <poname name="shroud"/>
        </placeobject>
      </frame>
      <frame id="1">
        <action><![CDATA[
          ActionPlay
          ActionEnd
        ]]></action>
        <framelabel label="_fadeIn" frame="1"/>
      </frame>
      <frame id="2">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="42" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="3">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="84" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="4">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="127" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="5">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="170" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="6">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="212" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="7">
        <action><![CDATA[
          EAPushString "FSCommand:"
          EAPushString "OnFadeInComplete"
          EAPushThis
          EAPushByte 2
          EAPushString "qualifyName"
          ActionCallFunction
          ActionStringConcat
          EAPushString ""
          ActionGetURL2
          ActionEnd
        ]]></action>
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="8">
      </frame>
      <frame id="9">
      </frame>
      <frame id="10">
      </frame>
      <frame id="11">
      </frame>
      <frame id="12">
      </frame>
      <frame id="13">
        <action><![CDATA[
          ActionStop
          ActionEnd
        ]]></action>
      </frame>
      <frame id="14">
        <action><![CDATA[
          ActionPlay
          ActionEnd
        ]]></action>
        <framelabel label="_fadeOut" frame="14"/>
      </frame>
      <frame id="15">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="212" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="16">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="170" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="17">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="127" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="18">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="84" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="19">
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="42" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
      <frame id="20">
        <action><![CDATA[
          EAPushValueOfVar "hideMainCount"
          EAPushUndefined
          ActionNewEquals
          ActionLogicalNot
          ActionDup
          ActionLogicalNot
          ActionBranchIfTrue label43
          ActionPop
          EAPushValueOfVar "hideMainCount"
          EAPushConstant "hideMainCount"
          EAPushValueOfVar "hideMainCount"
          ActionIncrement
          ActionSetVariable
          EAPushZero
          ActionNewEquals
          label43:
          ActionLogicalNot
          ActionBranchIfTrue label44
          EAPushValueOfVar "main"
          EAPushConstant "_visible"
          EAPushFalse
          ActionSetMember
          label44:
          ActionStop
          EAPushConstant "FSCommand:"
          EAPushConstant "OnFadeOutComplete"
          EAPushThis
          EAPushByte 2
          EAPushConstant "qualifyName"
          ActionCallFunction
          ActionStringConcat
          EAPushConstant ""
          ActionGetURL2
          ActionEnd
        ]]></action>
        <placeobject flags="Move|HasColorTransform" depth="11" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
        </placeobject>
      </frame>
    </frames>
  </movieclip>
  
  <shape id="1" top="0.000000" left="0.000000" bottom="99.949997" right="100.000000" geometry="1"/>
  <sprite id="2">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix" depth="1" character="1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <empty id="3"/>
  <empty id="4"/>
  <image id="5" image="5"/>
  <shape id="6" top="-72.000000" left="-90.500000" bottom="0.000000" right="90.500000" geometry="6"/>
  <sprite id="7">
  <frames>
    <frame id="0">
      <action><![CDATA[
        EAPushConstant ""
        EAPushByte 7
        EAPushValueOfVar "extern"
        EAGetNamedMember "InGame"
        ActionLogicalNot
        ActionDup
        ActionBranchIfTrue label45
        ActionPop
        EAPushValueOfVar "extern"
        EAGetNamedMember "RA3PublicBeta"
        EAPushConstant "1"
        ActionNewEquals
        label45:
        ActionSetProperty
        ActionStop
        ActionEnd
      ]]></action>
      <placeobject flags="HasCharacter|HasMatrix" depth="1" character="6" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <shape id="8" top="0.000000" left="0.000000" bottom="100.000000" right="100.000000" geometry="8"/>
  <sprite id="9">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix" depth="1" character="8" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="10">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix|HasClipAction" depth="1" character="9" rotm00="0.500015" rotm01="0.000000" rotm10="0.000000" rotm11="0.500000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <clipactions>
        <clipaction flags="Load" flags2="0" keycode="0"><![CDATA[
          EAPushString ""
          EAPushByte 7
          EAPushFalse
          ActionSetProperty
          ActionEnd
        ]]></clipaction>
        </clipactions>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="11">
  <frames>
    <frame id="0">
      <action><![CDATA[
        EAPushValueOfVar "initialized"
        ActionLogicalNot
        ActionLogicalNot
        ActionBranchIfTrue label46
        EAPushConstant "TacticalHUDSelectionDetails.swf"
        EAPushOne
        EAPushValueOfVar "selectionDetails"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "initialized"
        EAPushTrue
        ActionSetVariable
        label46:
        ActionStop
        ActionEnd
      ]]></action>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="1" character="10" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="selectionDetails"/>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="12">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix|HasClipAction" depth="1" character="9" rotm00="0.319977" rotm01="0.000000" rotm10="0.000000" rotm11="0.729965" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <clipactions>
        <clipaction flags="Load" flags2="0" keycode="0"><![CDATA[
          EAPushString ""
          EAPushByte 7
          EAPushFalse
          ActionSetProperty
          ActionEnd
        ]]></clipaction>
        </clipactions>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="13">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix|HasClipAction" depth="1" character="9" rotm00="1.940964" rotm01="0.000000" rotm10="0.000000" rotm11="0.245987" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <clipactions>
        <clipaction flags="Load" flags2="0" keycode="0"><![CDATA[
          EAPushString ""
          EAPushByte 7
          EAPushFalse
          ActionSetProperty
          ActionEnd
        ]]></clipaction>
        </clipactions>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="14">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix|HasClipAction" depth="1" character="9" rotm00="1.940964" rotm01="0.000000" rotm10="0.000000" rotm11="0.245987" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <clipactions>
        <clipaction flags="Load" flags2="0" keycode="0"><![CDATA[
          EAPushString ""
          EAPushByte 7
          EAPushFalse
          ActionSetProperty
          ActionEnd
        ]]></clipaction>
        </clipactions>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="15">
  <frames>
    <frame id="0">
      <action><![CDATA[
        function AddStage(flags:SupressSuper|SupressArguments|PreloadThis, regs:5, reg4:idArg, )
          EAPushRegister 4
          ActionToNumber
          ActionSetRegister 3
          ActionPop
          EAPushRegister 1
          EAPushRegister 3
          ActionToString
          ActionGetMember
          ActionSetRegister 2
          ActionPop
          EAPushRegister 2
          EAPushUndefined
          ActionNewEquals
          ActionLogicalNot
          ActionLogicalNot
          ActionBranchIfTrue label47
          EAPushZero
          EAPushRegister 2
          EACallNamedMethodPop "removeMovieClip"
        label47:
          EAPushRegister 3
          EAPushRegister 3
          ActionToString
          EAPushConstant "LoadMovieStage"
          EAPushByte 3
          EAPushRegister 1
          EAPushConstant "attachMovie"
          ActionCallMethod
          ActionSetRegister 2
          ActionPop
          EAPushRegister 2
          EAPushOne
          EAPushValueOfVar "Pointer"
          EAPushConstant "encode"
          ActionCallMethod
          ActionReturn
        end
        function RemoveStage(flags:SupressSuper|SupressArguments|PreloadThis, regs:5, reg4:idArg, )
          EAPushRegister 4
          ActionToNumber
          ActionSetRegister 3
          ActionPop
          EAPushRegister 1
          EAPushRegister 3
          ActionToString
          ActionGetMember
          ActionSetRegister 2
          ActionPop
          EAPushZero
          EAPushRegister 2
          EACallNamedMethodPop "removeMovieClip"
        end
        function onUnload()
          EAPushConstant "AddStage"
          ActionDelete2
          ActionPop
          EAPushConstant "RemoveStage"
          ActionDelete2
          ActionPop
          EAPushConstant "onUnload"
          ActionDelete2
          ActionPop
        end
        EAPushValueOfVar "initialized"
        ActionLogicalNot
        ActionLogicalNot
        ActionBranchIfTrue label48
        EAPushConstant "initialized"
        EAPushTrue
        ActionSetVariable
        EAPushConstant "FSCommand:"
        EAPushConstant "OnInitialized"
        EAPushThis
        EAPushByte 2
        EAPushConstant "qualifyName"
        ActionCallFunction
        ActionStringConcat
        EAPushConstant ""
        ActionGetURL2
        label48:
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
  </frames>
  </sprite>
  <sprite id="16">
  <frames>
    <frame id="0">
      <action><![CDATA[
        EAPushValueOfVar "initialized"
        ActionLogicalNot
        ActionLogicalNot
        ActionBranchIfTrue label49
        EAPushConstant "HelpBox.swf"
        EAPushOne
        EAPushValueOfVar "helpBox"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDObjectiveIndicatorStage.swf"
        EAPushOne
        EAPushValueOfVar "objectiveIndicatorStage"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDPlayerPowersBar.swf"
        EAPushOne
        EAPushValueOfVar "playerPowersBar"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "HUDTickerPanel.swf"
        EAPushOne
        EAPushValueOfVar "ticker"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDSpecialPowerTimers.swf"
        EAPushOne
        EAPushValueOfVar "specialPowerTimerDisplay"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "igm_replayControlPanel.swf"
        EAPushOne
        EAPushValueOfVar "replayControl"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDTelestratorControlPanel.swf"
        EAPushOne
        EAPushValueOfVar "telestratorControl"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDObserverControlPanel.swf"
        EAPushOne
        EAPushValueOfVar "observerControl"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "HUDVoiceChatControlPanel.swf"
        EAPushOne
        EAPushValueOfVar "voiceChatControl"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDCoOpAIOrderPanel.swf"
        EAPushOne
        EAPushValueOfVar "coOpAIOrderPanel"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDExperiencePanel.swf"
        EAPushOne
        EAPushValueOfVar "expPanel"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "initialized"
        EAPushTrue
        ActionSetVariable
        label49:
        ActionStop
        ActionEnd
      ]]></action>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="1" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="170.699997" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="objectiveIndicatorStage"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="3" character="4" rotm00="10.240005" rotm01="0.000000" rotm10="0.000000" rotm11="7.679993" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="telestratorSurface"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="5" character="4" rotm00="0.999985" rotm01="0.000000" rotm10="0.000000" rotm11="1.000107" tx="10.000000" ty="617.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="timerSurface"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="7" character="11" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="1365.000000" ty="768.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="lowerSidebar"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="9" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="737.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="ticker"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="11" character="4" rotm00="0.999985" rotm01="0.000000" rotm10="0.000000" rotm11="0.999954" tx="10.000000" ty="523.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="messageSurface"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="13" character="12" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="1065.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="voiceChatControl"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="15" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="1056.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="replayControl"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="17" character="13" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="868.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="observerControl"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="19" character="14" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="670.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="telestratorControl"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="21" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="240.000000" ty="768.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="specialPowerTimerDisplay"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="23" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="coOpAIOrderPanel"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="25" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="132.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="playerPowersBar"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="27" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="768.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="expPanel"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="29" character="15" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="170.699997" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="popUpMetaStage"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="31" character="3" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="helpBox"/>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="17">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix" depth="1" character="9" rotm00="10.240005" rotm01="0.000000" rotm10="0.000000" rotm11="0.960007" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix" depth="3" character="9" rotm00="10.240005" rotm01="0.000000" rotm10="0.000000" rotm11="0.960007" tx="0.000000" ty="672.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="18">
  <frames>
    <frame id="0">
      <action><![CDATA[
        EAPushValueOfVar "initialized"
        ActionLogicalNot
        ActionLogicalNot
        ActionBranchIfTrue label50
        EAPushValueOfVar "content"
        EAPushConstant "_visible"
        EAPushFalse
        ActionSetMember
        EAPushValueOfVar "_parent"
        EAGetNamedMember "letterBoxVisible"
        ActionLogicalNot
        ActionBranchIfTrue label51
        ActionGotoLabel "_fadeIn"
        ActionPlay
        label51:
        EAPushConstant "initialized"
        EAPushTrue
        ActionSetVariable
        label50:
        ActionEnd
      ]]></action>
      <action><![CDATA[
        EAGetStringVar "content"
        EAPushString "_visible"
        EAPushFalse
        ActionSetMember
        ActionEnd
      ]]></action>
      <framelabel label="_hide" frame="0"/>
      <placeobject flags="HasCharacter|HasMatrix|HasColorTransform|HasName" depth="1" character="17" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="content"/>
      </placeobject>
    </frame>
    <frame id="1">
      <action><![CDATA[
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
    <frame id="2">
      <action><![CDATA[
        EAGetStringVar "content"
        EAPushString "_visible"
        EAPushTrue
        ActionSetMember
        ActionEnd
      ]]></action>
      <framelabel label="_fadeIn" frame="2"/>
      <placeobject flags="Move|HasMatrix" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="1.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="3">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.900000" ty="0.000000" red="255" green="255" blue="255" alpha="25" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="4">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.800000" ty="0.000000" red="255" green="255" blue="255" alpha="50" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="5">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.700000" ty="0.000000" red="255" green="255" blue="255" alpha="76" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="6">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.600000" ty="0.000000" red="255" green="255" blue="255" alpha="101" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="7">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.500000" ty="0.000000" red="255" green="255" blue="255" alpha="127" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="8">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.400000" ty="0.000000" red="255" green="255" blue="255" alpha="153" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="9">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.300000" ty="0.000000" red="255" green="255" blue="255" alpha="178" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="10">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.200000" ty="0.000000" red="255" green="255" blue="255" alpha="204" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="11">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.100000" ty="0.000000" red="255" green="255" blue="255" alpha="229" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="12">
      <placeobject flags="Move|HasMatrix|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="13">
    </frame>
    <frame id="14">
    </frame>
    <frame id="15">
    </frame>
    <frame id="16">
    </frame>
    <frame id="17">
    </frame>
    <frame id="18">
    </frame>
    <frame id="19">
    </frame>
    <frame id="20">
    </frame>
    <frame id="21">
      <action><![CDATA[
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
    <frame id="22">
      <framelabel label="_fadeOut" frame="22"/>
      <placeobject flags="Move|HasMatrix" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="1.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="23">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="229" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="24">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="204" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="25">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="178" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="26">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="153" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="27">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="127" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="28">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="101" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="29">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="76" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="30">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="50" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="31">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="25" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="32">
      <action><![CDATA[
        ActionGotoLabel "_hide"
        ActionPlay
        ActionEnd
      ]]></action>
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <shape id="19" top="0.000000" left="-261.049988" bottom="292.000000" right="1.000000" geometry="19"/>
  <button id="20" top="0.000000" left="-261.049988" bottom="292.000000" right="1.000000">
    <vertexes>
      <vertex x="-261.049988" y="0.000000"/>
      <vertex x="-257.049988" y="42.000000"/>
      <vertex x="-261.049988" y="38.000000"/>
      <vertex x="-255.050003" y="58.000000"/>
      <vertex x="1.000000" y="0.000000"/>
      <vertex x="-257.049988" y="56.000000"/>
      <vertex x="-255.050003" y="228.000000"/>
      <vertex x="-237.050003" y="236.000000"/>
      <vertex x="-247.050003" y="236.000000"/>
      <vertex x="1.000000" y="292.000000"/>
      <vertex x="-233.050003" y="292.000000"/>
      <vertex x="-237.050003" y="288.000000"/>
    </vertexes>
    <triangles>
      <triangle v1="0" v2="1" v3="2"/>
      <triangle v1="3" v2="1" v3="4"/>
      <triangle v1="3" v2="5" v3="1"/>
      <triangle v1="6" v2="3" v3="7"/>
      <triangle v1="1" v2="0" v3="4"/>
      <triangle v1="6" v2="7" v3="8"/>
      <triangle v1="7" v2="3" v3="4"/>
      <triangle v1="7" v2="4" v3="9"/>
      <triangle v1="7" v2="10" v3="11"/>
      <triangle v1="10" v2="7" v3="9"/>
    </triangles>
    <buttonrecords>
      <buttonrecord flags="StateHit" character="19" depth="1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000"/>
    </buttonrecords>
  </button>
  <image id="21" image="21"/>
  <shape id="22" top="0.000000" left="-261.000000" bottom="291.000000" right="0.000000" geometry="22"/>
  <shape id="23" top="0.000000" left="-265.000000" bottom="293.000000" right="0.400000" geometry="23"/>
  <button id="24" top="0.000000" left="-265.000000" bottom="293.000000" right="0.400000">
    <vertexes>
      <vertex x="-265.000000" y="0.000000"/>
      <vertex x="-264.000000" y="0.000000"/>
      <vertex x="-265.000000" y="41.000000"/>
      <vertex x="-264.000000" y="42.000000"/>
      <vertex x="-263.000000" y="42.000000"/>
      <vertex x="-265.000000" y="42.000000"/>
      <vertex x="-264.000000" y="71.500000"/>
      <vertex x="-264.000000" y="66.000000"/>
      <vertex x="-263.000000" y="66.000000"/>
      <vertex x="-263.000000" y="0.000000"/>
      <vertex x="-262.000000" y="0.000000"/>
      <vertex x="-261.000000" y="0.000000"/>
      <vertex x="-254.000000" y="0.000000"/>
      <vertex x="-254.000000" y="87.000000"/>
      <vertex x="-263.000000" y="65.000000"/>
      <vertex x="-263.000000" y="77.000000"/>
      <vertex x="-263.500000" y="76.949997"/>
      <vertex x="-260.000000" y="82.500000"/>
      <vertex x="-208.000000" y="0.000000"/>
      <vertex x="-261.359375" y="81.415627"/>
      <vertex x="-262.187500" y="80.212502"/>
      <vertex x="-260.250000" y="82.349998"/>
      <vertex x="-261.843750" y="80.881248"/>
      <vertex x="-262.875000" y="78.875000"/>
      <vertex x="-261.100006" y="186.000000"/>
      <vertex x="-260.600006" y="187.074997"/>
      <vertex x="-261.125000" y="186.824997"/>
      <vertex x="-261.000000" y="171.500000"/>
      <vertex x="-261.000000" y="168.000000"/>
      <vertex x="-260.225006" y="167.399994"/>
      <vertex x="-260.875000" y="81.949997"/>
      <vertex x="-260.000000" y="83.000000"/>
      <vertex x="-259.462494" y="83.587502"/>
      <vertex x="-259.503113" y="166.740631"/>
      <vertex x="-260.000000" y="175.000000"/>
      <vertex x="-260.500000" y="174.949997"/>
      <vertex x="-261.000000" y="178.000000"/>
      <vertex x="-259.000000" y="187.000000"/>
      <vertex x="-260.200012" y="176.899994"/>
      <vertex x="-257.000000" y="0.000000"/>
      <vertex x="-256.015625" y="86.046875"/>
      <vertex x="-257.512512" y="85.137497"/>
      <vertex x="-256.000000" y="0.000000"/>
      <vertex x="-258.840637" y="84.121872"/>
      <vertex x="-258.218750" y="84.656250"/>
      <vertex x="-256.806244" y="85.618752"/>
      <vertex x="-255.000000" y="0.000000"/>
      <vertex x="-253.000000" y="0.000000"/>
      <vertex x="-248.000000" y="0.000000"/>
      <vertex x="-247.000000" y="0.000000"/>
      <vertex x="-255.225006" y="86.474998"/>
      <vertex x="-254.350006" y="86.849998"/>
      <vertex x="-211.000000" y="0.000000"/>
      <vertex x="-258.112488" y="165.362503"/>
      <vertex x="-257.443756" y="164.643753"/>
      <vertex x="-254.250000" y="161.750000"/>
      <vertex x="-256.828125" y="163.865631"/>
      <vertex x="-258.781250" y="166.081253"/>
      <vertex x="-260.000000" y="176.000000"/>
      <vertex x="-256.212494" y="163.087494"/>
      <vertex x="-164.000000" y="0.000000"/>
      <vertex x="-254.000000" y="88.000000"/>
      <vertex x="-254.000000" y="161.000000"/>
      <vertex x="0.000000" y="157.000000"/>
      <vertex x="-254.000000" y="161.500000"/>
      <vertex x="0.000000" y="154.000000"/>
      <vertex x="-254.000000" y="147.000000"/>
      <vertex x="-255.000000" y="162.000000"/>
      <vertex x="-255.649994" y="162.250000"/>
      <vertex x="-235.000000" y="236.500000"/>
      <vertex x="-109.000000" y="293.000000"/>
      <vertex x="-151.000000" y="0.000000"/>
      <vertex x="-260.075012" y="187.324997"/>
      <vertex x="-261.000000" y="201.000000"/>
      <vertex x="-261.000000" y="198.000000"/>
      <vertex x="-260.200012" y="198.074997"/>
      <vertex x="-260.000000" y="204.000000"/>
      <vertex x="-260.500000" y="203.899994"/>
      <vertex x="-260.000000" y="194.000000"/>
      <vertex x="-259.250000" y="187.750000"/>
      <vertex x="-259.000000" y="187.500000"/>
      <vertex x="-260.000000" y="188.000000"/>
      <vertex x="-254.000000" y="213.000000"/>
      <vertex x="-237.875000" y="233.625000"/>
      <vertex x="-259.649994" y="197.050003"/>
      <vertex x="-259.899994" y="195.949997"/>
      <vertex x="-260.000000" y="195.000000"/>
      <vertex x="-259.924988" y="197.562500"/>
      <vertex x="-259.725006" y="205.475006"/>
      <vertex x="-259.100006" y="206.625000"/>
      <vertex x="-258.387512" y="207.693756"/>
      <vertex x="-258.787506" y="207.199997"/>
      <vertex x="-257.500000" y="208.600006"/>
      <vertex x="-257.000000" y="209.000000"/>
      <vertex x="-257.987488" y="208.187500"/>
      <vertex x="-257.049988" y="210.000000"/>
      <vertex x="-256.387512" y="212.375000"/>
      <vertex x="-255.625000" y="213.125000"/>
      <vertex x="-257.149994" y="211.625000"/>
      <vertex x="-254.000000" y="215.000000"/>
      <vertex x="-254.000000" y="214.000000"/>
      <vertex x="-239.000000" y="233.000000"/>
      <vertex x="-254.324997" y="218.574997"/>
      <vertex x="-246.500000" y="230.000000"/>
      <vertex x="-253.625000" y="224.475006"/>
      <vertex x="-253.975006" y="221.524994"/>
      <vertex x="-252.000000" y="227.000000"/>
      <vertex x="-252.600006" y="226.800003"/>
      <vertex x="-249.050003" y="229.500000"/>
      <vertex x="-251.850006" y="228.100006"/>
      <vertex x="-251.112503" y="228.725006"/>
      <vertex x="-250.375000" y="229.350006"/>
      <vertex x="-248.000000" y="230.000000"/>
      <vertex x="-249.000000" y="230.000000"/>
      <vertex x="-247.000000" y="230.000000"/>
      <vertex x="-241.000000" y="232.500000"/>
      <vertex x="-246.000000" y="230.500000"/>
      <vertex x="-246.250000" y="230.250000"/>
      <vertex x="-245.350006" y="231.850006"/>
      <vertex x="-246.000000" y="231.000000"/>
      <vertex x="-244.100006" y="232.225006"/>
      <vertex x="-242.850006" y="232.600006"/>
      <vertex x="-241.000000" y="233.000000"/>
      <vertex x="-240.000000" y="233.000000"/>
      <vertex x="-236.937500" y="234.425003"/>
      <vertex x="-236.468750" y="234.824997"/>
      <vertex x="-235.250000" y="236.199997"/>
      <vertex x="-235.625000" y="235.712494"/>
      <vertex x="-236.046875" y="235.268753"/>
      <vertex x="-168.000000" y="293.000000"/>
      <vertex x="-235.000000" y="262.000000"/>
      <vertex x="-235.000000" y="237.000000"/>
      <vertex x="-234.000000" y="287.000000"/>
      <vertex x="-234.500000" y="287.000000"/>
      <vertex x="-224.000000" y="0.000000"/>
      <vertex x="-223.000000" y="0.000000"/>
      <vertex x="-222.000000" y="0.000000"/>
      <vertex x="-212.000000" y="0.000000"/>
      <vertex x="-209.000000" y="0.000000"/>
      <vertex x="-178.000000" y="0.000000"/>
      <vertex x="-177.000000" y="0.000000"/>
      <vertex x="-163.000000" y="0.000000"/>
      <vertex x="-161.000000" y="0.000000"/>
      <vertex x="-160.000000" y="0.000000"/>
      <vertex x="-153.000000" y="0.000000"/>
      <vertex x="-152.000000" y="0.000000"/>
      <vertex x="-118.000000" y="0.000000"/>
      <vertex x="0.000000" y="132.000000"/>
      <vertex x="-117.000000" y="0.000000"/>
      <vertex x="-106.000000" y="0.000000"/>
      <vertex x="0.000000" y="114.000000"/>
      <vertex x="0.000000" y="116.000000"/>
      <vertex x="-105.000000" y="0.000000"/>
      <vertex x="-100.000000" y="0.000000"/>
      <vertex x="0.000000" y="102.000000"/>
      <vertex x="-99.000000" y="0.000000"/>
      <vertex x="-94.000000" y="0.000000"/>
      <vertex x="0.000000" y="101.000000"/>
      <vertex x="-93.000000" y="0.000000"/>
      <vertex x="-83.000000" y="0.000000"/>
      <vertex x="-82.000000" y="0.000000"/>
      <vertex x="-81.000000" y="0.000000"/>
      <vertex x="0.000000" y="68.000000"/>
      <vertex x="-80.000000" y="0.000000"/>
      <vertex x="-76.000000" y="0.000000"/>
      <vertex x="-75.000000" y="0.000000"/>
      <vertex x="-68.000000" y="0.000000"/>
      <vertex x="-67.000000" y="0.000000"/>
      <vertex x="-64.000000" y="0.000000"/>
      <vertex x="0.000000" y="67.000000"/>
      <vertex x="-63.000000" y="0.000000"/>
      <vertex x="-59.000000" y="0.000000"/>
      <vertex x="-58.000000" y="0.000000"/>
      <vertex x="-52.000000" y="0.000000"/>
      <vertex x="-51.000000" y="0.000000"/>
      <vertex x="-47.000000" y="0.000000"/>
      <vertex x="-46.000000" y="0.000000"/>
      <vertex x="-41.000000" y="0.000000"/>
      <vertex x="-40.000000" y="0.000000"/>
      <vertex x="-19.000000" y="0.000000"/>
      <vertex x="0.000000" y="23.000000"/>
      <vertex x="-18.000000" y="0.000000"/>
      <vertex x="-6.000000" y="0.000000"/>
      <vertex x="0.000000" y="10.000000"/>
      <vertex x="-5.000000" y="0.000000"/>
      <vertex x="-2.000000" y="0.000000"/>
      <vertex x="0.187500" y="2.387500"/>
      <vertex x="0.350000" y="6.050000"/>
      <vertex x="0.000000" y="22.000000"/>
      <vertex x="0.000000" y="14.000000"/>
      <vertex x="-0.150000" y="0.875000"/>
      <vertex x="0.525000" y="3.900000"/>
      <vertex x="0.000000" y="115.000000"/>
      <vertex x="-1.000000" y="0.000000"/>
      <vertex x="0.000000" y="120.000000"/>
      <vertex x="-234.000000" y="288.000000"/>
      <vertex x="-233.293747" y="289.293762"/>
      <vertex x="0.000000" y="150.000000"/>
      <vertex x="0.000000" y="151.000000"/>
      <vertex x="-229.000000" y="291.000000"/>
      <vertex x="-232.225006" y="290.225006"/>
      <vertex x="-233.737503" y="288.737488"/>
      <vertex x="-232.850006" y="289.850006"/>
      <vertex x="-50.000000" y="293.000000"/>
      <vertex x="0.000000" y="274.000000"/>
      <vertex x="-5.000000" y="293.000000"/>
      <vertex x="0.000000" y="121.000000"/>
      <vertex x="0.000000" y="133.000000"/>
      <vertex x="0.000000" y="136.000000"/>
      <vertex x="0.000000" y="137.000000"/>
      <vertex x="-227.000000" y="292.000000"/>
      <vertex x="-3.000000" y="292.000000"/>
      <vertex x="-1.000000" y="288.000000"/>
      <vertex x="-0.950000" y="289.000000"/>
      <vertex x="-230.975006" y="290.975006"/>
      <vertex x="-228.000000" y="292.000000"/>
      <vertex x="-228.000000" y="291.000000"/>
      <vertex x="-227.000000" y="293.000000"/>
      <vertex x="-1.900000" y="291.850006"/>
      <vertex x="-1.387500" y="291.100006"/>
      <vertex x="0.000000" y="285.000000"/>
      <vertex x="-3.000000" y="293.000000"/>
      <vertex x="-4.000000" y="293.000000"/>
      <vertex x="0.000000" y="221.000000"/>
      <vertex x="-0.875000" y="290.350006"/>
      <vertex x="0.000000" y="155.000000"/>
      <vertex x="0.000000" y="156.000000"/>
      <vertex x="0.000000" y="167.000000"/>
      <vertex x="0.000000" y="168.000000"/>
      <vertex x="0.000000" y="173.000000"/>
      <vertex x="0.000000" y="174.000000"/>
      <vertex x="0.000000" y="184.000000"/>
      <vertex x="0.000000" y="185.000000"/>
      <vertex x="0.000000" y="190.000000"/>
      <vertex x="0.000000" y="191.000000"/>
      <vertex x="0.000000" y="209.000000"/>
      <vertex x="0.000000" y="210.000000"/>
      <vertex x="0.000000" y="222.000000"/>
      <vertex x="0.000000" y="223.000000"/>
      <vertex x="0.000000" y="224.000000"/>
      <vertex x="0.000000" y="264.000000"/>
      <vertex x="0.000000" y="265.000000"/>
      <vertex x="0.000000" y="266.000000"/>
      <vertex x="0.000000" y="267.000000"/>
      <vertex x="0.000000" y="269.000000"/>
      <vertex x="0.000000" y="270.000000"/>
      <vertex x="0.000000" y="272.000000"/>
      <vertex x="0.000000" y="273.000000"/>
      <vertex x="0.000000" y="286.000000"/>
      <vertex x="0.000000" y="287.000000"/>
      <vertex x="0.000000" y="288.000000"/>
    </vertexes>
    <triangles>
      <triangle v1="0" v2="1" v3="2"/>
      <triangle v1="3" v2="2" v3="4"/>
      <triangle v1="3" v2="5" v3="2"/>
      <triangle v1="6" v2="7" v3="8"/>
      <triangle v1="2" v2="1" v3="9"/>
      <triangle v1="10" v2="11" v3="2"/>
      <triangle v1="2" v2="12" v3="4"/>
      <triangle v1="13" v2="8" v3="14"/>
      <triangle v1="8" v2="15" v3="6"/>
      <triangle v1="15" v2="16" v3="6"/>
      <triangle v1="13" v2="17" v3="15"/>
      <triangle v1="13" v2="15" v3="8"/>
      <triangle v1="13" v2="14" v3="18"/>
      <triangle v1="2" v2="9" v3="10"/>
      <triangle v1="19" v2="20" v3="21"/>
      <triangle v1="19" v2="22" v3="20"/>
      <triangle v1="23" v2="15" v3="20"/>
      <triangle v1="24" v2="25" v3="26"/>
      <triangle v1="27" v2="28" v3="29"/>
      <triangle v1="30" v2="19" v3="21"/>
      <triangle v1="31" v2="17" v3="32"/>
      <triangle v1="20" v2="17" v3="21"/>
      <triangle v1="27" v2="29" v3="33"/>
      <triangle v1="27" v2="34" v3="35"/>
      <triangle v1="24" v2="36" v3="37"/>
      <triangle v1="15" v2="17" v3="20"/>
      <triangle v1="36" v2="38" v3="37"/>
      <triangle v1="39" v2="2" v3="11"/>
      <triangle v1="17" v2="40" v3="41"/>
      <triangle v1="42" v2="2" v3="39"/>
      <triangle v1="17" v2="43" v3="32"/>
      <triangle v1="43" v2="17" v3="44"/>
      <triangle v1="40" v2="45" v3="41"/>
      <triangle v1="41" v2="44" v3="17"/>
      <triangle v1="42" v2="46" v3="2"/>
      <triangle v1="4" v2="12" v3="47"/>
      <triangle v1="4" v2="48" v3="49"/>
      <triangle v1="4" v2="47" v3="48"/>
      <triangle v1="50" v2="40" v3="51"/>
      <triangle v1="17" v2="51" v3="40"/>
      <triangle v1="4" v2="52" v3="14"/>
      <triangle v1="17" v2="13" v3="51"/>
      <triangle v1="2" v2="46" v3="12"/>
      <triangle v1="53" v2="54" v3="34"/>
      <triangle v1="55" v2="54" v3="56"/>
      <triangle v1="34" v2="54" v3="55"/>
      <triangle v1="34" v2="57" v3="53"/>
      <triangle v1="57" v2="34" v3="27"/>
      <triangle v1="33" v2="57" v3="27"/>
      <triangle v1="58" v2="34" v3="55"/>
      <triangle v1="55" v2="56" v3="59"/>
      <triangle v1="60" v2="61" v3="13"/>
      <triangle v1="62" v2="63" v3="64"/>
      <triangle v1="65" v2="62" v3="66"/>
      <triangle v1="67" v2="55" v3="59"/>
      <triangle v1="55" v2="64" v3="58"/>
      <triangle v1="67" v2="59" v3="68"/>
      <triangle v1="69" v2="64" v3="70"/>
      <triangle v1="37" v2="38" v3="58"/>
      <triangle v1="66" v2="61" v3="71"/>
      <triangle v1="64" v2="37" v3="58"/>
      <triangle v1="72" v2="25" v3="37"/>
      <triangle v1="73" v2="74" v3="75"/>
      <triangle v1="75" v2="76" v3="73"/>
      <triangle v1="73" v2="76" v3="77"/>
      <triangle v1="78" v2="79" v3="80"/>
      <triangle v1="79" v2="78" v3="81"/>
      <triangle v1="82" v2="80" v3="83"/>
      <triangle v1="78" v2="80" v3="84"/>
      <triangle v1="84" v2="85" v3="86"/>
      <triangle v1="86" v2="78" v3="84"/>
      <triangle v1="76" v2="75" v3="87"/>
      <triangle v1="80" v2="82" v3="84"/>
      <triangle v1="25" v2="24" v3="37"/>
      <triangle v1="76" v2="87" v3="84"/>
      <triangle v1="88" v2="76" v3="89"/>
      <triangle v1="90" v2="91" v3="89"/>
      <triangle v1="92" v2="89" v3="93"/>
      <triangle v1="94" v2="90" v3="92"/>
      <triangle v1="90" v2="89" v3="92"/>
      <triangle v1="89" v2="76" v3="93"/>
      <triangle v1="95" v2="93" v3="82"/>
      <triangle v1="96" v2="82" v3="97"/>
      <triangle v1="82" v2="96" v3="95"/>
      <triangle v1="76" v2="84" v3="93"/>
      <triangle v1="95" v2="96" v3="98"/>
      <triangle v1="99" v2="100" v3="101"/>
      <triangle v1="102" v2="99" v3="103"/>
      <triangle v1="82" v2="101" v3="100"/>
      <triangle v1="84" v2="82" v3="93"/>
      <triangle v1="80" v2="37" v3="83"/>
      <triangle v1="104" v2="105" v3="106"/>
      <triangle v1="106" v2="107" v3="104"/>
      <triangle v1="106" v2="103" v3="108"/>
      <triangle v1="109" v2="106" v3="110"/>
      <triangle v1="108" v2="111" v3="110"/>
      <triangle v1="106" v2="108" v3="110"/>
      <triangle v1="106" v2="105" v3="103"/>
      <triangle v1="112" v2="113" v3="108"/>
      <triangle v1="103" v2="114" v3="108"/>
      <triangle v1="112" v2="108" v3="114"/>
      <triangle v1="115" v2="116" v3="117"/>
      <triangle v1="118" v2="119" v3="116"/>
      <triangle v1="116" v2="120" v3="118"/>
      <triangle v1="117" v2="103" v3="115"/>
      <triangle v1="103" v2="105" v3="102"/>
      <triangle v1="120" v2="116" v3="121"/>
      <triangle v1="122" v2="115" v3="123"/>
      <triangle v1="116" v2="115" v3="121"/>
      <triangle v1="101" v2="123" v3="115"/>
      <triangle v1="124" v2="83" v3="37"/>
      <triangle v1="99" v2="101" v3="115"/>
      <triangle v1="99" v2="115" v3="103"/>
      <triangle v1="125" v2="37" v3="64"/>
      <triangle v1="126" v2="127" v3="69"/>
      <triangle v1="64" v2="128" v3="125"/>
      <triangle v1="129" v2="130" v3="131"/>
      <triangle v1="132" v2="133" v3="130"/>
      <triangle v1="131" v2="69" v3="129"/>
      <triangle v1="64" v2="127" v3="128"/>
      <triangle v1="124" v2="37" v3="125"/>
      <triangle v1="82" v2="83" v3="101"/>
      <triangle v1="64" v2="69" v3="127"/>
      <triangle v1="49" v2="134" v3="4"/>
      <triangle v1="135" v2="136" v3="4"/>
      <triangle v1="136" v2="137" v3="4"/>
      <triangle v1="52" v2="138" v3="14"/>
      <triangle v1="18" v2="139" v3="13"/>
      <triangle v1="138" v2="18" v3="14"/>
      <triangle v1="137" v2="52" v3="4"/>
      <triangle v1="140" v2="60" v3="13"/>
      <triangle v1="141" v2="142" v3="61"/>
      <triangle v1="60" v2="141" v3="61"/>
      <triangle v1="143" v2="144" v3="61"/>
      <triangle v1="145" v2="71" v3="61"/>
      <triangle v1="144" v2="145" v3="61"/>
      <triangle v1="142" v2="143" v3="61"/>
      <triangle v1="140" v2="13" v3="139"/>
      <triangle v1="146" v2="147" v3="66"/>
      <triangle v1="148" v2="149" v3="150"/>
      <triangle v1="146" v2="148" v3="151"/>
      <triangle v1="152" v2="153" v3="154"/>
      <triangle v1="155" v2="156" v3="157"/>
      <triangle v1="153" v2="155" v3="157"/>
      <triangle v1="149" v2="152" v3="154"/>
      <triangle v1="158" v2="159" v3="157"/>
      <triangle v1="160" v2="161" v3="162"/>
      <triangle v1="159" v2="160" v3="162"/>
      <triangle v1="163" v2="164" v3="162"/>
      <triangle v1="165" v2="166" v3="162"/>
      <triangle v1="164" v2="165" v3="162"/>
      <triangle v1="161" v2="163" v3="162"/>
      <triangle v1="156" v2="158" v3="157"/>
      <triangle v1="146" v2="66" v3="71"/>
      <triangle v1="167" v2="168" v3="169"/>
      <triangle v1="170" v2="171" v3="169"/>
      <triangle v1="168" v2="170" v3="169"/>
      <triangle v1="172" v2="173" v3="169"/>
      <triangle v1="174" v2="175" v3="169"/>
      <triangle v1="173" v2="174" v3="169"/>
      <triangle v1="171" v2="172" v3="169"/>
      <triangle v1="176" v2="177" v3="169"/>
      <triangle v1="178" v2="179" v3="180"/>
      <triangle v1="177" v2="178" v3="169"/>
      <triangle v1="181" v2="182" v3="183"/>
      <triangle v1="184" v2="185" v3="186"/>
      <triangle v1="182" v2="184" v3="187"/>
      <triangle v1="179" v2="181" v3="188"/>
      <triangle v1="175" v2="176" v3="169"/>
      <triangle v1="182" v2="187" v3="183"/>
      <triangle v1="189" v2="181" v3="183"/>
      <triangle v1="190" v2="186" v3="185"/>
      <triangle v1="189" v2="188" v3="181"/>
      <triangle v1="180" v2="179" v3="188"/>
      <triangle v1="162" v2="167" v3="169"/>
      <triangle v1="169" v2="178" v3="180"/>
      <triangle v1="157" v2="159" v3="162"/>
      <triangle v1="186" v2="191" v3="184"/>
      <triangle v1="187" v2="184" v3="191"/>
      <triangle v1="149" v2="154" v3="150"/>
      <triangle v1="148" v2="192" v3="151"/>
      <triangle v1="148" v2="150" v3="192"/>
      <triangle v1="153" v2="157" v3="154"/>
      <triangle v1="190" v2="185" v3="193"/>
      <triangle v1="166" v2="167" v3="162"/>
      <triangle v1="194" v2="146" v3="151"/>
      <triangle v1="195" v2="132" v3="196"/>
      <triangle v1="66" v2="197" v3="198"/>
      <triangle v1="199" v2="200" v3="132"/>
      <triangle v1="201" v2="195" v3="196"/>
      <triangle v1="200" v2="202" v3="196"/>
      <triangle v1="132" v2="200" v3="196"/>
      <triangle v1="203" v2="204" v3="205"/>
      <triangle v1="147" v2="146" v3="206"/>
      <triangle v1="66" v2="207" v3="208"/>
      <triangle v1="66" v2="147" v3="207"/>
      <triangle v1="197" v2="66" v3="209"/>
      <triangle v1="208" v2="209" v3="66"/>
      <triangle v1="129" v2="210" v3="130"/>
      <triangle v1="194" v2="206" v3="146"/>
      <triangle v1="211" v2="212" v3="213"/>
      <triangle v1="214" v2="200" v3="199"/>
      <triangle v1="215" v2="216" v3="210"/>
      <triangle v1="216" v2="199" v3="132"/>
      <triangle v1="217" v2="210" v3="129"/>
      <triangle v1="210" v2="216" v3="130"/>
      <triangle v1="130" v2="216" v3="132"/>
      <triangle v1="70" v2="129" v3="69"/>
      <triangle v1="218" v2="211" v3="219"/>
      <triangle v1="219" v2="211" v3="213"/>
      <triangle v1="205" v2="212" v3="211"/>
      <triangle v1="205" v2="220" v3="212"/>
      <triangle v1="221" v2="222" v3="211"/>
      <triangle v1="205" v2="211" v3="222"/>
      <triangle v1="223" v2="203" v3="70"/>
      <triangle v1="219" v2="213" v3="224"/>
      <triangle v1="198" v2="65" v3="66"/>
      <triangle v1="225" v2="62" v3="65"/>
      <triangle v1="63" v2="62" v3="226"/>
      <triangle v1="226" v2="62" v3="225"/>
      <triangle v1="227" v2="70" v3="64"/>
      <triangle v1="228" v2="229" v3="70"/>
      <triangle v1="227" v2="228" v3="70"/>
      <triangle v1="64" v2="63" v3="227"/>
      <triangle v1="230" v2="231" v3="70"/>
      <triangle v1="232" v2="233" v3="70"/>
      <triangle v1="231" v2="232" v3="70"/>
      <triangle v1="234" v2="235" v3="70"/>
      <triangle v1="236" v2="223" v3="70"/>
      <triangle v1="235" v2="236" v3="70"/>
      <triangle v1="233" v2="234" v3="70"/>
      <triangle v1="229" v2="230" v3="70"/>
      <triangle v1="237" v2="238" v3="203"/>
      <triangle v1="239" v2="240" v3="203"/>
      <triangle v1="238" v2="239" v3="203"/>
      <triangle v1="241" v2="242" v3="203"/>
      <triangle v1="243" v2="244" v3="203"/>
      <triangle v1="242" v2="243" v3="203"/>
      <triangle v1="240" v2="241" v3="203"/>
      <triangle v1="245" v2="246" v3="203"/>
      <triangle v1="247" v2="204" v3="203"/>
      <triangle v1="246" v2="247" v3="203"/>
      <triangle v1="220" v2="248" v3="212"/>
      <triangle v1="249" v2="250" v3="212"/>
      <triangle v1="248" v2="249" v3="212"/>
      <triangle v1="204" v2="220" v3="205"/>
      <triangle v1="244" v2="245" v3="203"/>
      <triangle v1="223" v2="237" v3="203"/>
      <triangle v1="135" v2="4" v3="134"/>
    </triangles>
    <buttonrecords>
      <buttonrecord flags="StateHit" character="23" depth="1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000"/>
    </buttonrecords>
  </button>
  <image id="25" image="25"/>
  <shape id="26" top="0.000000" left="-265.000000" bottom="293.000000" right="0.000000" geometry="26"/>
  <shape id="27" top="0.000000" left="-265.049988" bottom="296.000000" right="-0.100000" geometry="27"/>
  <button id="28" top="0.000000" left="-265.049988" bottom="296.000000" right="-0.100000">
    <vertexes>
      <vertex x="-265.049988" y="0.000000"/>
      <vertex x="-257.049988" y="44.000000"/>
      <vertex x="-265.049988" y="36.000000"/>
      <vertex x="-0.100000" y="0.000000"/>
      <vertex x="-261.049988" y="74.000000"/>
      <vertex x="-257.049988" y="78.000000"/>
      <vertex x="-261.049988" y="154.000000"/>
      <vertex x="-257.049988" y="150.000000"/>
      <vertex x="-257.049988" y="224.000000"/>
      <vertex x="-235.050003" y="236.000000"/>
      <vertex x="-0.100000" y="296.000000"/>
      <vertex x="-235.050003" y="290.000000"/>
      <vertex x="-229.050003" y="296.000000"/>
    </vertexes>
    <triangles>
      <triangle v1="0" v2="1" v3="2"/>
      <triangle v1="1" v2="0" v3="3"/>
      <triangle v1="4" v2="5" v3="6"/>
      <triangle v1="6" v2="5" v3="7"/>
      <triangle v1="1" v2="3" v3="5"/>
      <triangle v1="8" v2="7" v3="9"/>
      <triangle v1="3" v2="7" v3="5"/>
      <triangle v1="10" v2="7" v3="3"/>
      <triangle v1="11" v2="9" v3="12"/>
      <triangle v1="10" v2="12" v3="9"/>
      <triangle v1="9" v2="7" v3="10"/>
    </triangles>
    <buttonrecords>
      <buttonrecord flags="StateHit" character="27" depth="1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000"/>
    </buttonrecords>
  </button>
  <image id="29" image="29"/>
  <shape id="30" top="0.000000" left="-265.000000" bottom="292.000000" right="0.000000" geometry="30"/>
  <sprite id="31">
  <frames>
    <frame id="0">
      <action><![CDATA[
        function OnCurrentFactionChanged(flags:SupressSuper|SupressArguments|SupressThis, regs:2, reg1:faction, )
          EAPushRegister 1
          ActionGotoExpression 1
        end
        function onUnload(flags:PreloadRoot|SupressSuper|SupressArguments|PreloadThis, regs:3, )
          EAPushRegister 1
          EAPushOne
          EAPushRegister 2
          EACallNamedMethodPop "DetachFactionObserver"
          EAPushConstant "OnCurrentFactionChanged"
          ActionDelete2
          ActionPop
          EAPushConstant "onUnload"
          ActionDelete2
          ActionPop
        end
        EAPushValueOfVar "factionSkinned"
        ActionLogicalNot
        ActionLogicalNot
        ActionBranchIfTrue label52
        EAPushZero
        EAPushValueOfVar "_root"
        EAPushConstant "GetCurrentFaction"
        ActionCallMethod
        ActionGotoExpression 1
        EAPushThis
        EAPushOne
        EAPushValueOfVar "_root"
        EACallNamedMethodPop "AttachFactionObserver"
        EAPushConstant "factionSkinned"
        EAPushTrue
        ActionSetVariable
        label52:
        ActionEnd
      ]]></action>
      <framelabel label="Allies" frame="0"/>
      <placeobject flags="HasCharacter|HasMatrix" depth="1" character="20" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-0.400000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix" depth="3" character="22" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="1">
    </frame>
    <frame id="2">
    </frame>
    <frame id="3">
    </frame>
    <frame id="4">
    </frame>
    <frame id="5">
    </frame>
    <frame id="6">
    </frame>
    <frame id="7">
    </frame>
    <frame id="8">
    </frame>
    <frame id="9">
      <action><![CDATA[
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
    <frame id="10">
      <removeobject depth="1"/>
      <framelabel label="Soviet" frame="10"/>
      <placeobject flags="HasCharacter|HasMatrix|HasRatio" depth="1" character="24" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-0.400000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000153" clipdepth="-1" unknown="0">
      </placeobject>
      <placeobject flags="Move|HasCharacter" depth="3" character="26" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="11">
    </frame>
    <frame id="12">
    </frame>
    <frame id="13">
    </frame>
    <frame id="14">
    </frame>
    <frame id="15">
    </frame>
    <frame id="16">
    </frame>
    <frame id="17">
    </frame>
    <frame id="18">
    </frame>
    <frame id="19">
      <action><![CDATA[
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
    <frame id="20">
      <removeobject depth="1"/>
      <framelabel label="Japan" frame="20"/>
      <placeobject flags="HasCharacter|HasMatrix|HasRatio" depth="1" character="28" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-0.400000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000305" clipdepth="-1" unknown="0">
      </placeobject>
      <placeobject flags="Move|HasCharacter" depth="3" character="30" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="21">
    </frame>
    <frame id="22">
    </frame>
    <frame id="23">
    </frame>
    <frame id="24">
    </frame>
    <frame id="25">
    </frame>
    <frame id="26">
    </frame>
    <frame id="27">
    </frame>
    <frame id="28">
    </frame>
    <frame id="29">
      <action><![CDATA[
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
  </frames>
  </sprite>
  <sprite id="32">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix" depth="1" character="9" rotm00="1.960007" rotm01="0.000000" rotm10="0.000000" rotm11="1.959976" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <empty id="33"/>
  <sprite id="34">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix|HasColorTransform" depth="1" character="33" rotm00="0.800003" rotm01="0.000000" rotm10="0.000000" rotm11="0.199997" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <font id="35" name="Lucida Sans">
  </font>
  <edittext id="36" top="-2.000000" left="72.000000" bottom="17.950001" right="191.949997" font="35" alignment="2" red="255" green="255" blue="255" alpha="255" height="14.000000" readonly="1" multiline="0" wordwrap="0">
    <ettext text="1000000"/>
    <etvar variable="text"/>
  </edittext>
  <sprite id="37">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix" depth="1" character="36" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-72.000000" ty="-0.200000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <shape id="38" top="0.000000" left="0.000000" bottom="100.000000" right="100.000000" geometry="38"/>
  <button id="39" top="0.000000" left="0.000000" bottom="100.000000" right="100.000000">
    <vertexes>
      <vertex x="0.000000" y="100.000000"/>
      <vertex x="0.000000" y="0.000000"/>
      <vertex x="100.000000" y="0.000000"/>
      <vertex x="100.000000" y="100.000000"/>
    </vertexes>
    <triangles>
      <triangle v1="0" v2="1" v3="2"/>
      <triangle v1="2" v2="3" v3="0"/>
    </triangles>
    <buttonrecords>
      <buttonrecord flags="StateHit" character="38" depth="1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000"/>
    </buttonrecords>
  </button>
  <sprite id="40">
  <frames>
    <frame id="0">
      <action><![CDATA[
        function SetVisibility(flags:SupressSuper|SupressArguments|SupressThis, regs:2, reg1:visArg, )
          EAPushConstant ""
          EAPushByte 7
          EAPushRegister 1
          EAPushZero
          ActionNewEquals
          ActionLogicalNot
          ActionSetProperty
        end
        function SetHighlighted(flags:SupressSuper|SupressArguments|SupressThis|PreloadGlobal, regs:4, reg3:highlightArg, )
          EAPushRegister 3
          EAPushZero
          ActionNewEquals
          ActionLogicalNot
          ActionSetRegister 2
          ActionPop
          EAPushRegister 2
          ActionLogicalNot
          ActionBranchIfTrue label53
          EAPushValueOfVar "highlightClip"
          EAPushUndefined
          ActionNewEquals
          ActionLogicalNot
          ActionBranchIfTrue label54
          EAPushConstant "highlightClip"
          EAPushValueOfVar "highlightDummy"
          EAPushOne
          EAPushRegister 1
          EACallNamedMethod "CreateHUDGadgetFlash"
        label54:
          ActionBranchAlways label55
        label53:
          EAPushZero
          EAPushValueOfVar "highlightClip"
          EACallNamedMethodPop "Close"
          EAPushConstant "highlightClip"
          EAPushUndefined
          ActionSetVariable
        label55:
        end
        function onUnload()
          EAPushZero
          EAPushValueOfVar "highlightClip"
          EACallNamedMethodPop "Close"
          EAPushConstant "SetVisibility"
          ActionDelete2
          ActionPop
          EAPushConstant "SetHighlighted"
          ActionDelete2
          ActionPop
          EAPushConstant "onUnload"
          ActionDelete2
          ActionPop
        end
        EAPushValueOfVar "initialized"
        ActionLogicalNot
        ActionLogicalNot
        ActionBranchIfTrue label56
        EAPushConstant "initialized"
        EAPushTrue
        ActionSetVariable
        EAPushConstant "FSCommand:"
        EAPushConstant "OnInitialized"
        EAPushThis
        EAPushByte 2
        EAPushConstant "qualifyName"
        ActionCallFunction
        ActionStringConcat
        EAPushConstant ""
        ActionGetURL2
        label56:
        ActionStop
        ActionEnd
      ]]></action>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="1" character="34" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="20.500000" ty="0.350000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="highlightDummy"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasClipAction" depth="3" character="37" rotm00="1.000412" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.500000" ty="0.500000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <clipactions>
        <clipaction flags="Load" flags2="0" keycode="0"><![CDATA[
          EAPushString "text"
          EAPushString "$"
          EAPushString "Resource"
          EAGetStringVar "_parent"
          EAPushByte 2
          EAPushString "qualifyName"
          ActionCallFunction
          ActionNewAdd
          ActionSetVariable
          ActionEnd
        ]]></clipaction>
        </clipactions>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix" depth="5" character="39" rotm00="1.210007" rotm01="0.000000" rotm10="0.000000" rotm11="0.184006" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="41">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix|HasClipAction" depth="1" character="9" rotm00="1.900192" rotm01="0.000000" rotm10="0.000000" rotm11="0.100006" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <clipactions>
        <clipaction flags="Load" flags2="0" keycode="0"><![CDATA[
          EAPushString ""
          EAPushByte 7
          EAPushFalse
          ActionSetProperty
          ActionEnd
        ]]></clipaction>
        </clipactions>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <empty id="42"/>
  <sprite id="43">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix|HasClipAction" depth="1" character="9" rotm00="0.999985" rotm01="0.000000" rotm10="0.000000" rotm11="0.299988" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <clipactions>
        <clipaction flags="Load" flags2="0" keycode="0"><![CDATA[
          EAPushString ""
          EAPushByte 7
          EAPushFalse
          ActionSetProperty
          ActionEnd
        ]]></clipaction>
        </clipactions>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="44">
  <frames>
    <frame id="0">
      <action><![CDATA[
        function OnContentLoaded(flags:SupressSuper|SupressArguments|SupressThis, regs:2, reg1:clip, )
          EAPushRegister 1
          EAPushValueOfVar "energyMeter"
          ActionNewEquals
          ActionLogicalNot
          ActionBranchIfTrue label57
          EAPushValueOfVar "energyMeter"
          EAPushConstant "helpSite"
          EAPushValueOfVar "energyMeterHelpSite"
          ActionSetMember
        label57:
        end
        function onUnload()
          EAPushConstant "OnContentLoaded"
          ActionDelete2
          ActionPop
          EAPushConstant "onUnload"
          ActionDelete2
          ActionPop
        end
        EAPushValueOfVar "initialized"
        ActionLogicalNot
        ActionLogicalNot
        ActionBranchIfTrue label58
        EAPushConstant "TacticalHUDCommandModeBar.swf"
        EAPushOne
        EAPushValueOfVar "commandModeBar"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDEnergyMeter.swf"
        EAPushOne
        EAPushValueOfVar "energyMeter"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDRadar.swf"
        EAPushOne
        EAPushValueOfVar "radar"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "TacticalHUDMainCommandBar.swf"
        EAPushOne
        EAPushValueOfVar "mainCommandBar"
        EACallNamedMethodPop "loadMovie"
        EAPushConstant "initialized"
        EAPushTrue
        ActionSetVariable
        label58:
        ActionStop
        ActionEnd
      ]]></action>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="1" character="31" rotm00="1.000397" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="sidebarFrame"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="5" character="10" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-221.000000" ty="256.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="mainCommandBar"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="7" character="32" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-209.500000" ty="14.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="radar"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="9" character="40" rotm00="1.000092" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-112.000000" ty="227.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="resourceDisplay"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="15" character="41" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-240.000000" ty="208.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="energyMeter"/>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName|HasClipAction" depth="17" character="42" rotm00="1.006287" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-269.000000" ty="17.049999" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="energyMeterHelpSite"/>
        <clipactions>
        <clipaction flags="Construct" flags2="0" keycode="0"><![CDATA[
          EAPushString "vertAlignment"
          EASetStringVar "top"
          EAPushString "horzAlignment"
          EASetStringVar "right"
          ActionEnd
        ]]></clipaction>
        </clipactions>
      </placeobject>
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="19" character="43" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="-222.000000" ty="225.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="commandModeBar"/>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="45">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix|HasName" depth="1" character="44" rotm00="0.999542" rotm01="0.000000" rotm10="0.000000" rotm11="1.000015" tx="271.899994" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="upperSidebar"/>
      </placeobject>
    </frame>
    <frame id="1">
    </frame>
    <frame id="2">
      <action><![CDATA[
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
    <frame id="3">
      <action><![CDATA[
        EAGetStringVar "upperSidebar"
        EAPushString "_visible"
        EAPushTrue
        ActionSetMember
        ActionPlay
        ActionEnd
      ]]></action>
      <framelabel label="_fadeIn" frame="3"/>
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="4">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="42" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="5">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="84" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="6">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="127" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="7">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="170" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="8">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="212" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="9">
      <action><![CDATA[
        EAGetStringVar "upperSidebar"
        EAPushString "_visible"
        EAPushTrue
        ActionSetMember
        ActionPlay
        ActionEnd
      ]]></action>
      <framelabel label="_on" frame="9"/>
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="10">
    </frame>
    <frame id="11">
    </frame>
    <frame id="12">
    </frame>
    <frame id="13">
    </frame>
    <frame id="14">
    </frame>
    <frame id="15">
      <action><![CDATA[
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
    <frame id="16">
      <action><![CDATA[
        ActionPlay
        ActionEnd
      ]]></action>
      <framelabel label="_fadeOut" frame="16"/>
    </frame>
    <frame id="17">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="212" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="18">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="170" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="19">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="127" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="20">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="84" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="21">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="42" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="22">
      <action><![CDATA[
        EAGetStringVar "upperSidebar"
        EAPushString "_visible"
        EAPushFalse
        ActionSetMember
        ActionStop
        ActionEnd
      ]]></action>
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <empty id="46"/>
  <empty id="47"/>
  <sprite id="48">
  <frames>
    <frame id="0">
      <action><![CDATA[
        function SetOpacity(flags:SupressSuper|SupressArguments|SupressThis, regs:2, reg1:opacity, )
          EAPushValueOfVar "box"
          EAPushConstant "_alpha"
          EAPushRegister 1
          EAPushByte 100
          ActionMultiply
          ActionSetMember
          EAPushConstant ""
          EAPushByte 7
          EAPushRegister 1
          EAPushZero
          ActionGreater
          ActionSetProperty
        end
        function onUnload()
          EAPushConstant "SetOpacity"
          ActionDelete2
          ActionPop
          EAPushConstant "onUnload"
          ActionDelete2
          ActionPop
        end
        EAPushValueOfVar "initialized"
        ActionLogicalNot
        ActionLogicalNot
        ActionBranchIfTrue label59
        EAPushConstant ""
        EAPushByte 7
        EAPushFalse
        ActionSetProperty
        EAPushConstant "initialized"
        EAPushTrue
        ActionSetVariable
        EAPushConstant "FSCommand:"
        EAPushConstant "OnInitialized"
        EAPushThis
        EAPushByte 2
        EAPushConstant "qualifyName"
        ActionCallFunction
        ActionStringConcat
        EAPushConstant ""
        ActionGetURL2
        label59:
        ActionStop
        ActionEnd
      ]]></action>
      <placeobject flags="HasCharacter|HasMatrix|HasColorTransform|HasName" depth="1" character="9" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="box"/>
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <shape id="49" top="0.000000" left="0.000000" bottom="100.000000" right="100.000000" geometry="49"/>
  <sprite id="50">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix" depth="1" character="49" rotm00="5.061996" rotm01="0.000000" rotm10="0.000000" rotm11="0.932007" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="1">
    </frame>
  </frames>
  </sprite>
  <sprite id="51">
  <frames>
    <frame id="0">
      <action><![CDATA[
        function TrackSite(flags:SupressSuper|SupressArguments|PreloadThis, regs:3, )
          EAPushConstant "x"
          EAPushValueOfVar "site"
          EAGetNamedMember "_x"
          EAPushConstant "y"
          EAPushValueOfVar "site"
          EAGetNamedMember "_y"
          EAPushByte 2
          ActionInitObject
          ActionSetRegister 2
          ActionPop
          EAPushRegister 2
          EAPushOne
          EAPushValueOfVar "site"
          EAGetNamedMember "_parent"
          EACallNamedMethodPop "localToGlobal"
          EAPushRegister 2
          EAPushOne
          EAPushRegister 1
          EACallNamedMethodPop "globalToLocal"
          EAPushConstant ""
          EAPushZero
          EAPushRegister 2
          EAGetNamedMember "x"
          ActionSetProperty
          EAPushConstant ""
          EAPushOne
          EAPushRegister 2
          EAGetNamedMember "y"
          EAPushConstant ""
          EAPushByte 9
          ActionGetProperty
          ActionSubtract
          ActionSetProperty
        end
        function OnSubtitlePanelSiteSet(flags:SupressSuper|SupressArguments|SupressThis, regs:2, reg1:panelSite, )
          EAPushConstant "site"
          EAPushRegister 1
          ActionSetVariable
          EAPushConstant "onEnterFrame"
          function ()
            EAPushZero
            EACallNamedFunctionPop "TrackSite"
          end
          ActionSetVariable
          EAPushZero
          EACallNamedFunctionPop "TrackSite"
        end
        function OnSubtitlePanelSiteCleared()
          EAPushConstant "onEnterFrame"
          ActionDelete2
          ActionPop
          EAPushConstant "site"
          EAPushNull
          ActionSetVariable
          EAPushConstant ""
          EAPushZero
          EAPushValueOfVar "baseLeft"
          ActionSetProperty
          EAPushConstant ""
          EAPushOne
          EAPushValueOfVar "baseBottom"
          EAPushConstant ""
          EAPushByte 9
          ActionGetProperty
          ActionSubtract
          ActionSetProperty
        end
        function onUnload(flags:PreloadRoot|SupressSuper|SupressArguments|SupressThis, regs:2, )
          EAPushNull
          EAPushOne
          EAPushRegister 1
          EACallNamedMethodPop "SetSubtitlePanel"
          EAPushConstant "TrackSite"
          ActionDelete2
          ActionPop
          EAPushConstant "OnSubtitlePanelSiteSet"
          ActionDelete2
          ActionPop
          EAPushConstant "OnSubtitlePanelSiteCleared"
          ActionDelete2
          ActionPop
          EAPushConstant "onEnterFrame"
          ActionDelete2
          ActionPop
          EAPushConstant "onUnload"
          ActionDelete2
          ActionPop
        end
        EAPushValueOfVar "initialized"
        ActionLogicalNot
        ActionLogicalNot
        ActionBranchIfTrue label60
        EAPushConstant "contentClip"
        EAPushConstant "_type"
        EAPushConstant "Render"
        EAPushThis
        EAPushByte 2
        EAPushConstant "qualifyName"
        ActionCallFunction
        EAPushOne
        ActionInitObject
        EAPushZero
        EAPushConstant "content"
        EAPushConstant "SubtitleRenderingSurfaceContentPlaceholder"
        EAPushByte 4
        EAPushThis
        EAPushConstant "attachMovie"
        ActionCallMethod
        ActionDefineLocal
        EAPushValueOfVar "contentClip"
        EAPushConstant "_y"
        EAPushZero
        EAPushValueOfVar "contentClip"
        EAGetNamedMember "_height"
        ActionSubtract
        ActionSetMember
        EAPushConstant "site"
        EAPushNull
        ActionSetVariable
        EAPushConstant "baseLeft"
        EAPushConstant ""
        EAPushZero
        ActionGetProperty
        ActionSetVariable
        EAPushConstant "baseBottom"
        EAPushConstant ""
        EAPushOne
        ActionGetProperty
        EAPushConstant ""
        EAPushByte 9
        ActionGetProperty
        ActionNewAdd
        ActionSetVariable
        EAPushThis
        EAPushOne
        EAPushValueOfVar "_root"
        EACallNamedMethodPop "SetSubtitlePanel"
        EAPushConstant "initialized"
        EAPushTrue
        ActionSetVariable
        label60:
        ActionStop
        ActionEnd
      ]]></action>
      <placeobject flags="HasCharacter|HasMatrix|HasColorTransform|HasName|HasClipAction" depth="3" character="50" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="-93.199997" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
        <poname name="sizer"/>
        <clipactions>
        <clipaction flags="Load" flags2="0" keycode="0"><![CDATA[
          EAPushString ""
          EAPushByte 7
          EAPushFalse
          ActionSetProperty
          ActionEnd
        ]]></clipaction>
        </clipactions>
      </placeobject>
    </frame>
    <frame id="1">
      <placeobject flags="HasCharacter|HasMatrix|HasRatio" depth="1" character="2" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000504" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000015" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
  </frames>
  </sprite>
  <sprite id="52">
  <frames>
    <frame id="0">
      <placeobject flags="HasCharacter|HasMatrix" depth="1" character="9" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="255" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="1">
      <action><![CDATA[
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
    <frame id="2">
      <framelabel label="_fade" frame="2"/>
    </frame>
    <frame id="3">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="218" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="4">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="182" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="5">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="145" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="6">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="109" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="7">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="72" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="8">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="36" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="9">
      <placeobject flags="Move|HasColorTransform" depth="1" character="-1" rotm00="1.000000" rotm01="0.000000" rotm10="0.000000" rotm11="1.000000" tx="0.000000" ty="0.000000" red="255" green="255" blue="255" alpha="0" ratio="0.000000" clipdepth="-1" unknown="0">
      </placeobject>
    </frame>
    <frame id="10">
      <removeobject depth="1"/>
      <action><![CDATA[
        EAPushString ""
        EAPushByte 7
        EAPushFalse
        ActionSetProperty
        ActionStop
        ActionEnd
      ]]></action>
    </frame>
  </frames>
  </sprite>
</aptdata>
```

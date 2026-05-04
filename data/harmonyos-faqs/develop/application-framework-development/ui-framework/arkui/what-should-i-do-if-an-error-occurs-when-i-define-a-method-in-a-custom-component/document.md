# What should I do if an error occurs when I define a method in a custom component?

**Symptom**

Some methods in the framework defined in @Component have the same names as those defined by developers in @Component. As a result, the methods in the framework are overridden, and the error message "is not callable" may be displayed or an application exception may occur.

**Solution**

To avoid runtime exceptions caused by the same name of a method defined by a developer in a custom component and a method defined by the custom component framework, developers can refer to the following table. Developers need to define different names for the methods listed in the table to prevent runtime exceptions.

| 
Names of Methods or Attributes Defined by the Custom Component Already

 |
| :-: |
| 

isRenderInProgress

 | 

isInitialRenderDone

 | 

runReuse\_

 | 

paramsGenerator\_

 |
| 

watchedProps

 | 

recycleManager\_

 | 

hasBeenRecycled\_

 | 

preventRecursiveRecycle\_

 |
| 

delayRecycleNodeRerender

 | 

delayRecycleNodeRerenderDeep

 | 

defaultConsume\_

 | 

reconnectConsume\_

 |
| 

providedVars\_

 | 

dirtyElementIdsNeedsUpdateSynchronously\_

 | 

localStoragebackStore\_

 | 

ownObservedPropertiesStore\_\_

 |
| 

get ownObservedPropertiesStore\_

 | 

obtainOwnObservedProperties

 | 

get localStorage\_

 | 

set localStorage\_

 |
| 

get isViewV2()

 | 

aboutToBeDeleted

 | 

aboutToBeDeletedInternal

 | 

purgeDeleteElmtId

 |
| 

purgeVariableDependenciesOnElmtIdOwnFunc

 | 

debugInfoStateVars

 | 

initAllowComponentFreeze

 | 

setActiveInternal

 |
| 

onActiveInternal

 | 

onInactiveInternal

 | 

purgeVariableDependenciesOnElmtId

 | 

initialRender

 |
| 

rerender

 | 

updateRecycleElmtId

 | 

updateStateVars

 | 

initialRenderView

 |
| 

UpdateElement

 | 

delayCompleteRerender

 | 

flushDelayCompleteRerender

 | 

forceRerenderNode

 |
| 

collectElementsNeedToUpdateSynchronously

 | 

viewPropertyHasChanged

 | 

uiNodeNeedUpdateV2

 | 

performDelayedUpdate

 |
| 

declareWatch

 | 

addProvidedVar

 | 

findProvidePU\_\_

 | 

initializeConsume

 |
| 

reconnectToConsume

 | 

disconnectedConsume

 | 

markElemenDirtyById

 | 

updateDirtyElements

 |
| 

observeComponentCreation

 | 

observeComponentCreation2

 | 

getOrCreateRecycleManager

 | 

getRecycleManager

 |
| 

hasRecycleManager

 | 

initRecycleManager

 | 

rebuildUpdateFunc

 | 

observeRecycleComponentCreation

 |
| 

aboutToReuseInternal

 | 

stopRecursiveRecycle

 | 

aboutToRecycleInternal

 | 

recycleSelf

 |
| 

isRecycled

 | 

UpdateLazyForEachElements

 | 

createStorageLink

 | 

createStorageProp

 |
| 

createLocalStorageLink

 | 

createLocalStorageProp

 | 

debugInfoView

 | 

debugInfoViewInternal

 |
| 

debugInfoDirtDescendantElementIds

 | 

debugInfoDirtDescendantElementIdsInternal

 | 

\_\_mkRepeatAPI

 | 

reuseOrCreateNewComponent

 |
| 

dirtDescendantElementIds\_

 | 

monitorIdsDelayedUpdate

 | 

monitorIdsDelayedUpdateForAddMonitor\_

 | 

computedIdsDelayedUpdate

 |
| 

recyclePoolV2\_

 | 

resetStateVarsOnReuse

 | 

aboutToReuseInternals

 | 

aboutToRecycleInternal

 |
| 

freezeRecycledComponent

 | 

unfreezeReusedComponent

 | 

getOrCreateRecyclePool

 | 

getRecyclePool

 |
| 

hasRecyclePool

 | 

cleanupRecycledElmtId

 | 

get isViewV2

 | 

purgeDeleteElmtId

 |
| 

aboutToBeDeletedInternal

 | 

initialRenderView

 | 

resetMonitorsOnReuse

 | 

resetComputed

 |
| 

resetConsumer

 | 

observeComponentCreation2

 | 

initParam

 | 

updateParam

 |
| 

resetParam

 | 

uiNodeNeedUpdateV2

 | 

updateDirtyElements

 | 

UpdateElement

 |
| 

getViewV2ChildById

 | 

addDelayedMonitorIdsForAddMonitor

 | 

addDelayedComputedIds

 | 

setActiveInternal

 |
| 

performDelayedUpdate

 | 

findProvidePU\_\_

 | 

get localStorage\_()

 | 

reuseOrCreateNewComponent

 |
| 

debugInfoDirtDescendantElementIdsInternal

 | 

debugInfoStateVars

 | 

\_\_mkRepeatAPI

 | 

debugInfoView

 |
| 

debugInfoViewInternal

 | 

debugInfoDirtDescendantElementIds

 | 

observeRecycleComponentCreation

 | 

debugInfo\_\_

 |
| 

recycleSelf

 | 

finalizeConstruction

 | 

hasBeenRecycled\_

 | 

paramsGenerator\_

 |
| 

inactiveComponents\_

 | 

get isReusable\_()

 | 

compareNumber

 | 

currentlyRenderedElmtIdStack\_

 |
| 

dirtDescendantElementIds\_

 | 

dirtRetakenElementIds\_

 | 

parent\_

 | 

renderingPaused

 |
| 

isDeleting\_

 | 

isCompFreezeAllowed\_

 | 

prebuildFuncQueues

 | 

propertyChangedFuncQueues

 |
| 

extraInfo\_

 | 

\_\_isBlockRecycleOrReuse\_\_

 | 

elmtIdsDelayedUpdate\_

 | 

prebuildPhase\_

 |
| 

isPrebuilding\_

 | 

prebuildingElmtId\_

 | 

doRecycle

 | 

doReuse

 |
| 

nativeViewPartialUpdate

 | 

create

 | 

createRecycle

 | 

markNeedUpdate

 |
| 

syncInstanceId

 | 

restoreInstanceId

 | 

getInstanceId

 | 

markStatic

 |
| 

finishUpdateFunc

 | 

setCardId

 | 

getCardId

 | 

elmtIdExists

 |
| 

isLazyItemRender

 | 

isFirstRender

 | 

findChildByIdForPreview

 | 

resetRecycleCustomNode

 |
| 

queryNavDestinationInfo

 | 

queryNavigationInfo

 | 

queryRouterPageInfo

 | 

getUIContext

 |
| 

sendStateInfo

 | 

getUniqueId

 | 

setIsV2

 | 

getDialogController

 |
| 

allowReusableV2Descendant

 | 

id\_\_()

 | 

updateId

 | 

scheduleDelayedUpdate

 |
| 

get elmtIdsDelayedUpdate

 | 

setParent

 | 

getParent

 | 

removeChild

 |
| 

aboutToBeDeleted

 | 

isDeleting

 | 

setDeleting

 | 

setDeleteStatusRecursively

 |
| 

isCompFreezeAllowed

 | 

setActiveCount

 | 

getChildViewV2ForElmtId

 | 

purgeVariableDependenciesOnElmtIdOwnFunc

 |
| 

debugInfo\_\_

 | 

debugInfoRegisteredElmtIds

 | 

debugInfoElmtIds

 | 

dumpStateVars

 |
| 

debugInfoStateVars

 | 

isViewActive

 | 

purgeVariableDependenciesOnElmtId

 | 

initialRender

 |
| 

rerender

 | 

get isViewV2

 | 

updateRecycleElmtId

 | 

updateStateVars

 |
| 

UpdateElement

 | 

dumpReport

 | 

forceCompleteRerender

 | 

\_\_ClearAllRecyle\_\_PUV2ViewBase\_\_Internal

 |
| 

forceRerenderNode

 | 

hasNodeUpdateFunc

 | 

pauseRendering

 | 

restoreRendering

 |
| 

forEachUpdateFunction

 | 

getNodeById

 | 

getCurrentlyRenderedElmtId

 | 

debugInfoViewHierarchy

 |
| 

debugInfoUpdateFuncByElmtId

 | 

debugInfoUpdateFuncByElmtIdInternal

 | 

debugInfoInactiveComponents

 | 

\_\_mkRepeatAPI

 |
| 

findViewInHierarchy

 | 

onDumpInfo

 | 

printDFXHeader

 | 

processOnDumpCommands

 |
| 

traverseChildDoRecycleOrReuse

 | 

processPropertyChangedFuncQueue

 | 

setPrebuildPhase

 | 

isNeedBuildPrebuildCmd

 |
| 

prebuildComponent

 | 

isEnablePrebuildInMultiFrame

 | 

ifElseBranchUpdateFunctionDirtyRetaken

 | 

onDumpInspector

 |
| 

prebuildPhase\_

 | 

activeCount\_

 | 

isView\_

 | 

childrenWeakrefMap\_

 |
| 

builderNodeWeakrefMap\_

 | 

updateFuncByElmtId

 | 

id\_

 | 

shareLocalStorage\_

 |
| 

\_\_parentViewBuildNode\_\_

 | 

\_\_enableBuilderNodeConsume\_\_

 | 

\_\_elmtId2Repeat\_\_\_

 | 

arkThemeScopeManager

 |
| 

ifElseBranchUpdateFunctionDirtyRetaken

 | 

forceCompleteRerender

 | 

forceRerenderNode

 | 

purgeDeleteElmtId

 |
| 

findProvidePU\_\_

 | 

id\_\_()

 | 

debugInfo\_\_()

 | 

debugInfoElmtId

 |
| 

getChildById

 | 

addChild

 | 

setParentBuilderNode\_\_

 | 

addChildBuilderNode

 |
| 

propagateToChildrenToConnected

 | 

removeChildBuilderNode

 | 

clearChildBuilderNode

 | 

propagateToChildrenToDisconnected

 |
| 

purgeDeletedElmtIds

 | 

updateStateVarsOfChildByElmtId

 | 

createOrGetNode

 | 

ifElseBranchUpdateFunction

 |
| 

setArkThemeScopeManager

 | 

onWillApplyThemeInternally

 | 

getShareLocalStorage

 | 

setShareLocalStorage

 |
| 

propagateToChildren

 | 

setActiveInternal

 |    |    |

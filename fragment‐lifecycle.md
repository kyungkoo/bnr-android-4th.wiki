```mermaid
stateDiagram-v2

onAttach --> onCreate
onCreate --> onCreateView
onCreateView --> onViewCreated
onViewCreated --> onStart
onStart --> onResume
onResume --> onPuase
onPuase --> onStop
onStop --> onDestoryView
onDestoryView --> onDestory
onDestory --> onDetach

```
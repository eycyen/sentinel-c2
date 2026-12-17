stateDiagram-v2
    [*] --> Idle

    Idle --> Ready : check() [criteria met]
    Idle --> Failed : check() [criteria not met]

    Failed --> Idle : periodic check (Clock) [criteria met]
    note right of Failed
        Stores failure reason locally
        to prevent class explosion.
        Idle and Failed are excluded
        from heartbeat timeout checks.
    end note

    Ready --> Idle : operator disarm / abort
    Ready --> InMission : startMission()

    InMission --> Completed : mission completed
    InMission --> Failsafe : battery < threshold / no-fly zone

    Completed --> Failsafe : battery < threshold / no-fly zone
    Completed --> Idle : return to base completed

    Failsafe --> Idle : return to base completed [automatic] / toast alert

    Ready --> Disconnected : heartbeat timeout / toast alert
    InMission --> Disconnected : heartbeat timeout / toast alert
    Failsafe --> Disconnected : heartbeat timeout / toast alert
    Completed --> Disconnected : heartbeat timeout / toast alert

    Disconnected --> Failsafe : signal restored
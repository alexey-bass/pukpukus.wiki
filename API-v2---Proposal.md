# cabins status
All timestamps are relative to current `uptime` of the system.

    Request URL: /status/
    Response:
    {
        "states": (array) [
            {
                "name": (string) "c1",
                "is-open": (boolean) true,
                "counter-closed": (int) 13
            },
            ...
        ],
        "uptime": (int) 4652789,
        "uptime-overlaps": (int) 0,
        "last-updated": (int) 4652135,
        "last-updated-overlaps": (int) 0
    }
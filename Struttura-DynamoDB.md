Conversation {
    message: {
       sender: String,
       text: String,
       timestamp: String   
    }[],
    session_id: String
}

Guest {
    company: String,
    conversation: Conversation[],
    met: String[],
    name: String
}

Rule {
    ac_list: String[],
    ac_mode: int,
    enabled: boolean,
    id: int,
    name: String,
    targets: {
       company: String,
       member: String,
       name: String
    }[],
    task: {
       params: Object,
       task: String
    }
}

Task {
    type: String
}

User {
    first_name: String,
    last_name: String,
    password: String,
    slack_channel: String,
    sr_id: String,
    username: String
}

Agent {
    lang: String,
    name: String,
    token: String
}
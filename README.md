erDiagram
    USERS {
        bigint id PK
        varchar username
        varchar account UK
        varchar password
        varchar email UK
        varchar avatar
        tinyint gender
        date birthday
        varchar phone
        varchar signature
        decimal longitude
        decimal latitude
        datetime location_update_time
        varchar followers_count
        varchar following_count
        varchar likes_count
        varchar favorites_count
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    COURTS {
        bigint id PK
        varchar court_name
        varchar court_number UK
        tinyint court_type
        varchar floor_type
        varchar location
        decimal price_per_hour
        decimal peak_price
        text description
        varchar facilities
        varchar cover_image
        int capacity
        tinyint status
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    COURT_TIME_SLOTS {
        bigint id PK
        varchar slot_name
        time start_time
        time end_time
        tinyint is_peak
        int sort_order
        tinyint status
        datetime create_time
        datetime update_time
    }

    COURT_BOOKINGS {
        bigint id PK
        varchar booking_no UK
        bigint user_id FK
        bigint court_id FK
        date schedule_date
        bigint time_slot_id FK
        int duration
        decimal total_price
        varchar contact_name
        varchar contact_phone
        int player_count
        varchar remark
        tinyint status
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    COURT_SCHEDULES {
        bigint id PK
        bigint court_id FK
        date schedule_date
        bigint time_slot_id FK
        tinyint status
        bigint booking_id FK
        datetime create_time
        datetime update_time
    }

    NOTES {
        bigint id PK
        bigint user_id FK
        varchar title
        text content
        varchar cover_image
        varchar location
        tinyint visibility
        bigint view_count
        bigint like_count
        bigint comment_count
        bigint collect_count
        bigint share_count
        tinyint status
        double hot_score
        datetime published_at
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    NOTE_IMAGES {
        bigint id PK
        bigint note_id FK
        varchar image_url
        int sort_order
        int width
        int height
        datetime create_time
    }

    NOTE_COMMENTS {
        bigint id PK
        bigint note_id FK
        bigint user_id FK
        varchar content
        bigint parent_id FK
        bigint reply_to_user_id FK
        bigint like_count
        tinyint status
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    NOTE_LIKES {
        bigint id PK
        bigint note_id FK
        bigint user_id FK
        datetime create_time
    }

    NOTE_FAVORITES {
        bigint id PK
        bigint note_id FK
        bigint user_id FK
        datetime create_time
    }

    NOTE_COMMENT_LIKES {
        bigint id PK
        bigint comment_id FK
        bigint user_id FK
        datetime create_time
    }

    USER_FOLLOWS {
        bigint id PK
        bigint follower_id FK
        bigint following_id FK
        datetime create_time
    }

    TOPICS {
        bigint id PK
        varchar name UK
        varchar description
        varchar cover_image
        bigint note_count
        bigint follow_count
        tinyint status
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    NOTE_TOPICS {
        bigint id PK
        bigint note_id FK
        bigint topic_id FK
        datetime create_time
    }

    MATCH_REQUESTS {
        bigint id PK
        bigint user_id FK
        decimal longitude
        decimal latitude
        tinyint status
        varchar matched_user_ids
        datetime create_time
        datetime match_time
        datetime expire_time
        tinyint deleted
    }

    MATCH_HISTORY {
        bigint id PK
        bigint user1_id FK
        bigint user2_id FK
        decimal distance
        datetime match_time
        tinyint is_chat_created
        datetime create_time
    }

    CHAT_SESSIONS {
        bigint id PK
        bigint user1_id FK
        bigint user2_id FK
        varchar last_message
        datetime last_message_time
        int user1_unread_count
        int user2_unread_count
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    CHAT_MESSAGES {
        bigint id PK
        bigint sender_id FK
        bigint receiver_id FK
        bigint session_id FK
        tinyint message_type
        varchar content
        varchar image_url
        tinyint is_read
        datetime create_time
        tinyint deleted
    }

    NOTIFICATIONS {
        bigint id PK
        bigint receiver_id FK
        bigint sender_id FK
        tinyint notification_type
        bigint related_id
        varchar content
        tinyint is_read
        datetime create_time
        tinyint deleted
    }

    NEWS {
        bigint id PK
        varchar title
        text content
        varchar summary
        varchar news_image
        datetime published_at
        bigint author_id FK
        bigint view_count
        bigint like_count
        bigint comment_count
        tinyint status
        decimal hot_score
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    NEWS_COMMENT {
        bigint id PK
        bigint user_id FK
        bigint news_id FK
        text content
        bigint like_count
        bigint parent_id FK
        bigint reply_to_user_id FK
        tinyint status
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    NEWS_LIKE {
        bigint id PK
        bigint user_id FK
        bigint news_id FK
        datetime create_time
    }

    CAROUSEL {
        bigint id PK
        varchar image_id UK
        varchar image_url
        varchar title
        varchar link_type
        varchar link_value
        varchar description
        int sort_order
        tinyint status
        datetime create_time
        datetime update_time
        tinyint deleted
    }

    %% 关系定义
    USERS ||--o{ COURT_BOOKINGS : "预订"
    USERS ||--o{ NOTES : "发布"
    USERS ||--o{ NOTE_COMMENTS : "评论"
    USERS ||--o{ NOTE_LIKES : "点赞"
    USERS ||--o{ NOTE_FAVORITES : "收藏"
    USERS ||--o{ NOTE_COMMENT_LIKES : "评论点赞"
    USERS ||--o{ USER_FOLLOWS : "关注者"
    USERS ||--o{ USER_FOLLOWS : "被关注者"
    USERS ||--o{ MATCH_REQUESTS : "发起约球"
    USERS ||--o{ MATCH_HISTORY : "约球历史"
    USERS ||--o{ CHAT_MESSAGES : "发送消息"
    USERS ||--o{ CHAT_MESSAGES : "接收消息"
    USERS ||--o{ CHAT_SESSIONS : "参与会话"
    USERS ||--o{ NOTIFICATIONS : "接收通知"
    USERS ||--o{ NOTIFICATIONS : "发送通知"
    USERS ||--o{ NEWS : "发布新闻"
    USERS ||--o{ NEWS_COMMENT : "新闻评论"
    USERS ||--o{ NEWS_LIKE : "新闻点赞"

    COURTS ||--o{ COURT_BOOKINGS : "被预订"
    COURTS ||--o{ COURT_SCHEDULES : "排期"
    
    COURT_TIME_SLOTS ||--o{ COURT_BOOKINGS : "时间段"
    COURT_TIME_SLOTS ||--o{ COURT_SCHEDULES : "时间段"
    
    COURT_BOOKINGS ||--o{ COURT_SCHEDULES : "关联排期"

    NOTES ||--o{ NOTE_IMAGES : "包含图片"
    NOTES ||--o{ NOTE_COMMENTS : "被评论"
    NOTES ||--o{ NOTE_LIKES : "被点赞"
    NOTES ||--o{ NOTE_FAVORITES : "被收藏"
    NOTES ||--o{ NOTE_TOPICS : "关联话题"

    NOTE_COMMENTS ||--o{ NOTE_COMMENT_LIKES : "被点赞"
    NOTE_COMMENTS ||--o{ NOTE_COMMENTS : "回复"

    TOPICS ||--o{ NOTE_TOPICS : "包含笔记"

    CHAT_SESSIONS ||--o{ CHAT_MESSAGES : "包含消息"

    NEWS ||--o{ NEWS_COMMENT : "被评论"
    NEWS ||--o{ NEWS_LIKE : "被点赞"
    
    NEWS_COMMENT ||--o{ NEWS_COMMENT : "回复"

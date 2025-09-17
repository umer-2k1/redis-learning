# Redis Guide

## What is Redis?

Redis (Remote Dictionary Server) is an open-source, in-memory data structure store that can be used as a database, cache, and message broker. It supports various data structures and is known for its exceptional performance.

### Key Features:
- **In-memory storage**: Extremely fast read/write operations
- **Persistence**: Optional data persistence to disk
- **Multiple data types**: Strings, hashes, lists, sets, sorted sets, etc.
- **Atomic operations**: All operations are atomic
- **Pub/Sub messaging**: Built-in publish/subscribe functionality
- **Clustering**: Horizontal scaling support
- **Lua scripting**: Execute custom scripts server-side

## Installation and Setup

### Installation (Ubuntu):
```bash
sudo apt update
sudo apt install redis-server
```

### Installation (macOS):
```bash
brew install redis
```

### Start Redis Server:
```bash
redis-server
```

### Connect to Redis CLI:
```bash
redis-cli
```

## Basic Redis Commands

### Connection and Server Commands

```bash
# Test connection
PING
# Response: PONG

# Get server information
INFO

# Select database (Redis has 16 databases by default, indexed 0-15)
SELECT 1

# Get current database
INFO keyspace

# Clear current database
FLUSHDB

# Clear all databases
FLUSHALL

# Quit
QUIT
```

## Data Types and Commands

### 1. Strings

Strings are the most basic data type in Redis.

```bash
# Set a key-value pair
SET name "John Doe"

# Get value by key
GET name

# Set with expiration (seconds)
SETEX session:user1 3600 "active"

# Set if key doesn't exist
SETNX counter 1

# Set multiple key-value pairs
MSET key1 "value1" key2 "value2" key3 "value3"

# Get multiple values
MGET key1 key2 key3

# Increment/Decrement (for numeric strings)
SET counter 10
INCR counter        # Returns 11
DECR counter        # Returns 10
INCRBY counter 5    # Returns 15
DECRBY counter 3    # Returns 12

# String length
STRLEN name

# Append to string
APPEND name " Smith"

# Get substring
GETRANGE name 0 4   # Returns "John "

# Check if key exists
EXISTS name
```

### 2. Lists

Lists are ordered collections of strings.

```bash
# Add elements to the left (beginning)
LPUSH mylist "world"
LPUSH mylist "hello"

# Add elements to the right (end)
RPUSH mylist "!"

# Get list length
LLEN mylist

# Get elements by range (0 = first, -1 = last)
LRANGE mylist 0 -1

# Get element by index
LINDEX mylist 1

# Remove and return first element
LPOP mylist

# Remove and return last element
RPOP mylist

# Insert before/after existing element
LINSERT mylist BEFORE "world" "beautiful"

# Remove elements by value
LREM mylist 1 "hello"  # Remove first occurrence

# Set element at specific index
LSET mylist 0 "hi"

# Trim list to specified range
LTRIM mylist 0 2
```

### 3. Sets

Sets are unordered collections of unique strings.

```bash
# Add members to set
SADD myset "apple"
SADD myset "banana" "cherry"

# Get all members
SMEMBERS myset

# Check if member exists
SISMEMBER myset "apple"

# Get set size
SCARD myset

# Remove member
SREM myset "banana"

# Pop random member
SPOP myset

# Get random member(s) without removing
SRANDMEMBER myset 2

# Set operations
SADD set1 "a" "b" "c"
SADD set2 "b" "c" "d"

# Union
SUNION set1 set2

# Intersection
SINTER set1 set2

# Difference
SDIFF set1 set2

# Store results of set operations
SUNIONSTORE result set1 set2
```

### 4. Hashes

Hashes are collections of field-value pairs, perfect for representing objects.

```bash
# Set hash fields
HSET user:1000 name "John Doe"
HSET user:1000 email "john@example.com" age 30

# Get hash field
HGET user:1000 name

# Get multiple hash fields
HMGET user:1000 name email

# Get all fields and values
HGETALL user:1000

# Get all field names
HKEYS user:1000

# Get all values
HVALS user:1000

# Check if field exists
HEXISTS user:1000 name

# Delete field
HDEL user:1000 age

# Get number of fields
HLEN user:1000

# Increment numeric field
HINCRBY user:1000 age 1

# Set field if it doesn't exist
HSETNX user:1000 country "USA"
```

### 5. Sorted Sets (ZSets)

Sorted sets are collections of unique strings ordered by score.

```bash
# Add members with scores
ZADD leaderboard 100 "player1"
ZADD leaderboard 85 "player2" 92 "player3"

# Get members by rank (lowest to highest score)
ZRANGE leaderboard 0 -1

# Get members by rank with scores
ZRANGE leaderboard 0 -1 WITHSCORES

# Get members by rank (highest to lowest score)
ZREVRANGE leaderboard 0 -1 WITHSCORES

# Get member rank (0-based, lowest score = 0)
ZRANK leaderboard "player2"

# Get reverse rank (highest score = 0)
ZREVRANK leaderboard "player2"

# Get member score
ZSCORE leaderboard "player1"

# Get members by score range
ZRANGEBYSCORE leaderboard 80 95

# Count members in score range
ZCOUNT leaderboard 80 95

# Remove member
ZREM leaderboard "player2"

# Increment member score
ZINCRBY leaderboard 10 "player3"

# Get sorted set size
ZCARD leaderboard
```

## Advanced Features

### 1. Key Expiration and TTL

```bash
# Set key with expiration
SET temp "value"
EXPIRE temp 60      # Expires in 60 seconds

# Set expiration time (Unix timestamp)
EXPIREAT temp 1609459200

# Check time to live
TTL temp

# Remove expiration
PERSIST temp

# Set key with expiration in one command
SETEX temp 30 "temporary value"
```

### 2. Pattern Matching and Key Management

```bash
# Find keys by pattern
KEYS user:*         # Find all keys starting with "user:"
KEYS *name*         # Find all keys containing "name"

# Scan keys (better for production)
SCAN 0 MATCH user:* COUNT 10

# Get key type
TYPE mykey

# Rename key
RENAME oldkey newkey

# Delete keys
DEL key1 key2 key3

# Get random key
RANDOMKEY
```

### 3. Transactions

```bash
# Start transaction
MULTI
SET key1 "value1"
INCR counter
EXEC

# Discard transaction
MULTI
SET key1 "value1"
DISCARD

# Watch keys for changes (optimistic locking)
WATCH mykey
MULTI
SET mykey "newvalue"
EXEC
```

### 4. Publish/Subscribe

```bash
# Subscribe to channel
SUBSCRIBE news sports

# Subscribe to pattern
PSUBSCRIBE news:*

# Publish message
PUBLISH news "Breaking: Redis is awesome!"

# List active channels
PUBSUB CHANNELS

# Get number of subscribers
PUBSUB NUMSUB news sports
```

### 5. Lua Scripting

```bash
# Execute Lua script
EVAL "return redis.call('SET', 'mykey', 'myvalue')" 0

# Script with keys and arguments
EVAL "return redis.call('INCR', KEYS[1])" 1 mycounter

# Load script and get SHA
SCRIPT LOAD "return redis.call('GET', KEYS[1])"

# Execute loaded script by SHA
EVALSHA <sha1> 1 mykey
```

## Configuration and Performance

### 1. Configuration Commands

```bash
# Get configuration parameter
CONFIG GET maxmemory

# Set configuration parameter
CONFIG SET maxmemory 100mb

# Get all configuration
CONFIG GET *

# Rewrite config file
CONFIG REWRITE
```

### 2. Persistence

Redis offers two persistence options:

**RDB (Redis Database Backup)**
```bash
# Manual snapshot
SAVE        # Blocking save
BGSAVE      # Background save

# Last save time
LASTSAVE

# Configuration
CONFIG SET save "900 1 300 10 60 10000"
```

**AOF (Append Only File)**
```bash
# Enable AOF
CONFIG SET appendonly yes

# Rewrite AOF
BGREWRITEAOF
```

### 3. Memory Management

```bash
# Get memory usage info
INFO memory

# Get memory usage of specific key
MEMORY USAGE mykey

# Get database memory statistics
INFO keyspace
```

## Common Use Cases and Examples

### 1. Caching

```bash
# Cache user data
SETEX user:1000:profile 3600 '{"name":"John","email":"john@example.com"}'

# Cache with fallback
GET user:1000:profile
# If null, fetch from database and cache
SETEX user:1000:profile 3600 <data_from_db>
```

### 2. Session Management

```bash
# Store session data
HMSET session:abc123 user_id 1000 username "john" last_seen 1609459200
EXPIRE session:abc123 1800

# Update session
HSET session:abc123 last_seen 1609459260
EXPIRE session:abc123 1800
```

### 3. Rate Limiting

```bash
# Simple rate limiting (10 requests per minute)
SET rate_limit:user:1000 1 EX 60 NX
INCR rate_limit:user:1000
# Check if count > 10, then deny
```

### 4. Real-time Analytics

```bash
# Track page views
INCR pageviews:homepage:2024-01-15
INCR pageviews:total

# Unique visitors using sets
SADD visitors:2024-01-15 "user:1000"
SCARD visitors:2024-01-15
```

### 5. Leaderboards

```bash
# Game leaderboard
ZADD game:scores 1500 "player1" 1200 "player2" 1800 "player3"

# Get top 10 players
ZREVRANGE game:scores 0 9 WITHSCORES

# Get player rank
ZREVRANK game:scores "player1"
```

## Best Practices

### 1. Key Naming Conventions
- Use consistent patterns: `object:id:field`
- Examples: `user:1000:profile`, `session:abc123`, `cache:product:1000`

### 2. Memory Optimization
- Use appropriate data types
- Set TTL on temporary data
- Use Redis data structures efficiently

### 3. Security
```bash
# Set password (in redis.conf or via command)
CONFIG SET requirepass mypassword

# Authenticate
AUTH mypassword

# Disable dangerous commands
CONFIG SET rename-command FLUSHALL ""
```

### 4. Monitoring
```bash
# Monitor Redis commands in real-time
MONITOR

# Get Redis statistics
INFO stats

# Get slow queries
SLOWLOG GET 10
```

## Common Commands Summary

| Command | Purpose | Example |
|---------|---------|---------|
| SET | Set string value | `SET name "John"` |
| GET | Get string value | `GET name` |
| LPUSH/RPUSH | Add to list | `LPUSH mylist "item"` |
| SADD | Add to set | `SADD myset "member"` |
| HSET | Set hash field | `HSET user:1 name "John"` |
| ZADD | Add to sorted set | `ZADD scores 100 "player1"` |
| EXPIRE | Set expiration | `EXPIRE key 60` |
| DEL | Delete key | `DEL key1 key2` |
| EXISTS | Check key existence | `EXISTS mykey` |
| TYPE | Get key type | `TYPE mykey` |

This guide covers Redis fundamentals through advanced features.

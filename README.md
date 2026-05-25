# Lab 3: Caltrain Thread Synchronization

A thread synchronization problem implemented in C using **POSIX mutexes and condition variables**. Models a train station where passengers wait for a train, board when seats are available, and the train only departs once all boarding is complete.

---

## Problem Statement

- Passengers arrive at the station and wait for a train
- When a train arrives with `N` free seats, up to `N` waiting passengers may board
- The train must not depart until all boarding passengers have called `station_on_board()`
- The train must return immediately if there are no waiting passengers or no free seats

---

## Files

| File | Description |
|------|-------------|
| `caltrain.h` | Station struct definition and function signatures |
| `caltrain.c` | Synchronization implementation |
| `caltrain_runner.c` | Test harness that simulates trains and passengers |
| `repeat.sh` | Stress test script — runs the simulation 1000 times |

---

## Build & Run

```bash
gcc -o caltrain caltrain_runner.c caltrain.c -lpthread
./caltrain
```

### Stress Test (1000 runs)
```bash
chmod +x repeat.sh
./repeat.sh
cat final_result.out
```

---

## Station API

```c
void station_init(struct station *station);
// Initialize the station — call once before anything else

void station_load_train(struct station *station, int count);
// Called when a train arrives with 'count' free seats
// Blocks until all available seats are filled and all boarding passengers are seated
// Returns immediately if no waiting passengers or count == 0

void station_wait_for_train(struct station *station);
// Called by each passenger — blocks until a train arrives with a free seat
// Returns once the passenger has a seat (but before calling on_board)

void station_on_board(struct station *station);
// Called by each passenger after they are seated
// Signals the train that one more passenger has fully boarded
```

---

## Synchronization Design

The `station` struct contains:

| Field | Purpose |
|-------|---------|
| `waiting_passengers` | Count of passengers waiting for a train |
| `empty_seats` | Count of available seats on the current train |
| `passengers_boarding` | Count of passengers who have a seat but haven't called `on_board` yet |
| `mutex` | Protects all shared state |
| `train_arrived` | Condition — wakes waiting passengers when a train arrives |
| `all_aboard` | Condition — wakes the train when all boarding is complete |

### Key invariant
`station_load_train` blocks while:
```
(empty_seats > 0 AND waiting_passengers > 0) OR passengers_boarding > 0
```

---

## Implementation Details

- `station_wait_for_train` — passenger increments `waiting_passengers`, waits on `train_arrived`, then claims a seat by decrementing `empty_seats` and incrementing `passengers_boarding`
- `station_on_board` — decrements `passengers_boarding` and signals `all_aboard`
- `station_load_train` — broadcasts `train_arrived` to wake all waiting passengers, then waits on `all_aboard` until the train can safely depart

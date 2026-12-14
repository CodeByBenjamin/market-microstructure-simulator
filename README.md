# Market Microstructure Simulator

A limit order book simulator written in C++20. Several types of trading agents trade against each other in a simulated market, and you can watch it run in real time (price chart, order book, depth chart).

I built it to learn how an exchange matches orders and how prices come out of many traders acting at once.

**Status:** first version (v1). It works, but it still needs tests and benchmarks. See [Roadmap](#roadmap).

---

## Preview

### Simulation
![Simulation](assets/sim.gif)

### Simulation Summary
![Overview](assets/stats.png)

---

## What it does

**Order book**
- Matches orders by price, then by time (first in, first out at the same price)
- Supports limit orders, partial fills and cancellations
- Tracks capital and inventory for every trader

**Agents**
- Market makers: quote both sides, adjust prices based on their inventory
- Momentum traders: follow recent price moves
- Contrarian traders: bet on prices moving back after a short-term swing
- Fundamental traders: trade against their own estimate of fair value
- Noise traders: random background orders

**Stats**
- Profit and loss per trader
- Inventory distribution
- Mid-price range over the run
- A check that inventory is conserved (nothing is created or lost in trades)

**Visualization (SFML)**
- Candlestick chart
- Live order book
- Cumulative depth chart

---

## Design notes

- **Order reuse:** orders live in one vector (`orderPool`) and finished orders hand their slot back to a free-slot stack, so slots get reused instead of allocating a new order each time. The vector reserves space for 100,000 orders up front. The book still uses `std::map` and `std::vector` internally, so this is not allocation-free, and I haven't benchmarked it yet.
- **Reproducible runs:** there is one global `mt19937`. Set `deterministicSeed = true` in `SimulationConfig.h` to use a fixed seed (42). By default it seeds from the clock, and the seed is printed at startup so a run can be repeated.
- **Strategies are separate:** each agent type implements a small `TradeStrategy` interface (a virtual `decide()` call), so adding a new agent type doesn't touch the order book.
- **Tick order:** each tick, the agent groups run in a fixed order and submit their orders. After that, the queued orders are matched in random order, so no agent gets a fixed advantage within a tick.

### How the order book works

- Bids and asks are each a `std::map` from price to a price level (bids sorted high to low, asks low to high). Prices are integer ticks, not floating point.
- Each price level keeps its orders in a vector in arrival order, and matching walks through it from the front. That gives price priority first, then time priority among orders already resting in the book.
- Cancelling and filling don't remove entries from the middle of a level. The entry is skipped later when its order ID no longer matches the order stored in that slot.
- Finding an order to cancel goes through a hash map from order ID to its slot in the pool.
- Buyers lock funds and sellers lock stock when they place an order, so a trader can't spend the same money or shares twice.

### Structure

```
LimitOrderBook   - matching and trade execution
Trader           - capital, inventory, PnL, active orders
Strategies       - decision logic for each agent type
Simulation Clock - runs the simulation tick by tick
Visualization    - chart, order book and depth rendering
```

---

## Build and run

Requirements: a C++20 compiler, CMake 3.28+, Git (SFML is downloaded by CMake).

```bash
mkdir build
cd build
cmake ..
cmake --build .
```

The font is loaded from the `fonts` folder in the repo, so you can run the program from any directory.

**Windows:** run `MarketSim.exe` from `bin/Debug`.

**Linux (Ubuntu/Debian):** SFML needs a few system packages first:

```bash
sudo apt install libx11-dev libxrandr-dev libxcursor-dev libxi-dev libudev-dev libgl1-mesa-dev libfreetype-dev
```

Then build as above (Release is the default) and run `./bin/MarketSim` from the `build` folder. It opens a fullscreen window, so it needs a desktop session.

GitHub Actions builds the project on Windows, Linux (GCC and Clang) and macOS on every push.

---

## Roadmap

- [ ] Unit tests for the matching logic (price-time priority, partial fills, cancels)
- [ ] Benchmarks (orders per second, latency per order)

---

## License

MIT

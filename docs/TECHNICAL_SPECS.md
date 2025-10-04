# Technical Specifications
## McDonald's Order Management System - Node.js Implementation

### Document Information
- **Version**: 1.0
- **Date**: 2024
- **Implementation**: Node.js CLI Application
- **Target Environment**: GitHub Actions

---

## 1. System Architecture

### 1.1 High-Level Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   CLI Interface │────│  Order Manager  │────│  Queue Manager  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │              ┌─────────────────┐              │
         └──────────────│  Bot Manager    │──────────────┘
                        └─────────────────┘
                                 │
                        ┌─────────────────┐
                        │ Processing      │
                        │ Engine          │
                        └─────────────────┘
```

### 1.2 Component Responsibilities

#### CLI Interface
- Command parsing and validation
- User interaction handling
- Output formatting and logging
- Result file generation

#### Order Manager
- Order creation and ID generation
- Order lifecycle management
- Status tracking and updates
- Timestamp management

#### Queue Manager
- Priority queue implementation
- VIP/Normal order segregation
- FIFO ordering within categories
- Thread-safe queue operations

#### Bot Manager
- Bot lifecycle management
- Bot state tracking
- Assignment and deassignment
- Concurrent bot coordination

#### Processing Engine
- Order-bot assignment logic
- Processing simulation (10-second timer)
- Completion handling
- Event coordination

---

## 2. Data Models

### 2.1 Order Model
```javascript
class Order {
  constructor(type) {
    this.id = OrderManager.getNextId();
    this.type = type; // 'NORMAL' | 'VIP'
    this.status = 'PENDING'; // 'PENDING' | 'PROCESSING' | 'COMPLETE'
    this.createdAt = this.getCurrentTime();
    this.completedAt = null;
    this.assignedBot = null;
  }

  getCurrentTime() {
    return new Date().toTimeString().split(' ')[0]; // HH:MM:SS
  }
}
```

### 2.2 Bot Model
```javascript
class Bot {
  constructor() {
    this.id = BotManager.getNextId();
    this.status = 'IDLE'; // 'IDLE' | 'PROCESSING'
    this.currentOrder = null;
    this.createdAt = this.getCurrentTime();
    this.processingTimer = null;
  }

  getCurrentTime() {
    return new Date().toTimeString().split(' ')[0]; // HH:MM:SS
  }
}
```

### 2.3 System State Model
```javascript
class SystemState {
  constructor() {
    this.orders = new Map(); // orderId -> Order
    this.bots = new Map(); // botId -> Bot
    this.pendingQueue = new PriorityQueue();
    this.completedOrders = [];
    this.nextOrderId = 1;
    this.nextBotId = 1;
  }
}
```

---

## 3. Core Algorithms

### 3.1 Priority Queue Implementation
```javascript
class PriorityQueue {
  constructor() {
    this.vipQueue = []; // FIFO for VIP orders
    this.normalQueue = []; // FIFO for normal orders
  }

  enqueue(order) {
    if (order.type === 'VIP') {
      this.vipQueue.push(order);
    } else {
      this.normalQueue.push(order);
    }
  }

  dequeue() {
    // VIP orders have priority
    if (this.vipQueue.length > 0) {
      return this.vipQueue.shift();
    }
    if (this.normalQueue.length > 0) {
      return this.normalQueue.shift();
    }
    return null;
  }

  isEmpty() {
    return this.vipQueue.length === 0 && this.normalQueue.length === 0;
  }

  size() {
    return this.vipQueue.length + this.normalQueue.length;
  }
}
```

### 3.2 Bot Assignment Algorithm
```javascript
class BotAssignmentEngine {
  static assignOrderToBot(systemState) {
    // Find idle bot
    const idleBot = Array.from(systemState.bots.values())
      .find(bot => bot.status === 'IDLE');
    
    if (!idleBot) return null;

    // Get next order from priority queue
    const nextOrder = systemState.pendingQueue.dequeue();
    if (!nextOrder) return null;

    // Assign order to bot
    idleBot.status = 'PROCESSING';
    idleBot.currentOrder = nextOrder.id;
    nextOrder.status = 'PROCESSING';
    nextOrder.assignedBot = idleBot.id;

    return { bot: idleBot, order: nextOrder };
  }
}
```

### 3.3 Order Processing Simulation
```javascript
class ProcessingEngine {
  static processOrder(bot, order, systemState) {
    const processingTime = 10000; // 10 seconds in milliseconds
    
    bot.processingTimer = setTimeout(() => {
      // Complete the order
      order.status = 'COMPLETE';
      order.completedAt = new Date().toTimeString().split(' ')[0];
      
      // Free the bot
      bot.status = 'IDLE';
      bot.currentOrder = null;
      bot.processingTimer = null;
      
      // Move to completed orders
      systemState.completedOrders.push(order);
      
      // Try to assign next order
      this.tryAssignNextOrder(systemState);
    }, processingTime);
  }

  static tryAssignNextOrder(systemState) {
    const assignment = BotAssignmentEngine.assignOrderToBot(systemState);
    if (assignment) {
      this.processOrder(assignment.bot, assignment.order, systemState);
    }
  }
}
```

---

## 4. Concurrency Management

### 4.1 Thread Safety Considerations
```javascript
class ConcurrencyManager {
  constructor() {
    this.operationQueue = [];
    this.isProcessing = false;
  }

  async executeOperation(operation) {
    return new Promise((resolve, reject) => {
      this.operationQueue.push({ operation, resolve, reject });
      this.processQueue();
    });
  }

  async processQueue() {
    if (this.isProcessing || this.operationQueue.length === 0) {
      return;
    }

    this.isProcessing = true;
    
    while (this.operationQueue.length > 0) {
      const { operation, resolve, reject } = this.operationQueue.shift();
      try {
        const result = await operation();
        resolve(result);
      } catch (error) {
        reject(error);
      }
    }
    
    this.isProcessing = false;
  }
}
```

### 4.2 Bot Removal Safety
```javascript
class SafeBotRemoval {
  static removeBotSafely(systemState) {
    const bots = Array.from(systemState.bots.values());
    if (bots.length === 0) return null;

    // Get the newest bot (LIFO)
    const newestBot = bots[bots.length - 1];
    
    // If bot is processing, interrupt and return order to queue
    if (newestBot.status === 'PROCESSING') {
      const order = systemState.orders.get(newestBot.currentOrder);
      
      // Clear the processing timer
      if (newestBot.processingTimer) {
        clearTimeout(newestBot.processingTimer);
      }
      
      // Return order to pending
      order.status = 'PENDING';
      order.assignedBot = null;
      systemState.pendingQueue.enqueue(order);
    }
    
    // Remove bot from system
    systemState.bots.delete(newestBot.id);
    return newestBot;
  }
}
```

---

## 5. CLI Interface Design

### 5.1 Command Structure
```javascript
class CLIInterface {
  constructor(systemState) {
    this.systemState = systemState;
    this.commands = {
      'new-normal-order': () => this.createNormalOrder(),
      'new-vip-order': () => this.createVIPOrder(),
      'add-bot': () => this.addBot(),
      'remove-bot': () => this.removeBot(),
      'status': () => this.showStatus(),
      'help': () => this.showHelp(),
      'exit': () => this.exit()
    };
  }

  async processCommand(command) {
    const handler = this.commands[command.toLowerCase()];
    if (handler) {
      return await handler();
    } else {
      return `Unknown command: ${command}`;
    }
  }
}
```

### 5.2 Output Formatting
```javascript
class OutputFormatter {
  static formatSystemStatus(systemState) {
    const timestamp = new Date().toTimeString().split(' ')[0];
    
    return {
      timestamp,
      pendingOrders: systemState.pendingQueue.size(),
      completedOrders: systemState.completedOrders.length,
      activeBots: Array.from(systemState.bots.values()).length,
      idleBots: Array.from(systemState.bots.values())
        .filter(bot => bot.status === 'IDLE').length,
      processingBots: Array.from(systemState.bots.values())
        .filter(bot => bot.status === 'PROCESSING').length
    };
  }

  static formatOrderDetails(order) {
    return {
      id: order.id,
      type: order.type,
      status: order.status,
      createdAt: order.createdAt,
      completedAt: order.completedAt,
      assignedBot: order.assignedBot
    };
  }
}
```

---

## 6. Error Handling Strategy

### 6.1 Error Types and Handling
```javascript
class ErrorHandler {
  static handleOrderCreationError(error) {
    console.error(`Order creation failed: ${error.message}`);
    return { success: false, error: error.message };
  }

  static handleBotOperationError(error) {
    console.error(`Bot operation failed: ${error.message}`);
    return { success: false, error: error.message };
  }

  static handleProcessingError(error, order, bot) {
    console.error(`Processing error for order ${order.id}: ${error.message}`);
    
    // Reset order and bot states
    order.status = 'PENDING';
    order.assignedBot = null;
    bot.status = 'IDLE';
    bot.currentOrder = null;
    
    if (bot.processingTimer) {
      clearTimeout(bot.processingTimer);
      bot.processingTimer = null;
    }
    
    return { success: false, error: error.message };
  }
}
```

### 6.2 Graceful Degradation
```javascript
class GracefulDegradation {
  static handleSystemOverload(systemState) {
    const maxOrders = 1000;
    const maxBots = 100;
    
    if (systemState.orders.size > maxOrders) {
      throw new Error('System capacity exceeded: too many orders');
    }
    
    if (systemState.bots.size > maxBots) {
      throw new Error('System capacity exceeded: too many bots');
    }
  }

  static handleMemoryPressure() {
    if (process.memoryUsage().heapUsed > 100 * 1024 * 1024) { // 100MB
      console.warn('High memory usage detected');
      // Implement cleanup if necessary
    }
  }
}
```

---

## 7. Testing Strategy

### 7.1 Unit Test Structure
```javascript
// Example test structure
describe('OrderManager', () => {
  test('should create order with unique ID', () => {
    const order1 = new Order('NORMAL');
    const order2 = new Order('VIP');
    expect(order1.id).not.toBe(order2.id);
  });

  test('should assign correct timestamps', () => {
    const order = new Order('NORMAL');
    expect(order.createdAt).toMatch(/^\d{2}:\d{2}:\d{2}$/);
  });
});

describe('PriorityQueue', () => {
  test('should prioritize VIP orders', () => {
    const queue = new PriorityQueue();
    const normalOrder = new Order('NORMAL');
    const vipOrder = new Order('VIP');
    
    queue.enqueue(normalOrder);
    queue.enqueue(vipOrder);
    
    expect(queue.dequeue()).toBe(vipOrder);
    expect(queue.dequeue()).toBe(normalOrder);
  });
});
```

### 7.2 Integration Test Scenarios
```javascript
describe('End-to-End Workflow', () => {
  test('complete order processing workflow', async () => {
    const system = new OrderManagementSystem();
    
    // Create orders
    const order1 = system.createOrder('NORMAL');
    const order2 = system.createOrder('VIP');
    
    // Add bot
    const bot = system.addBot();
    
    // Wait for processing
    await new Promise(resolve => setTimeout(resolve, 11000));
    
    // Verify completion
    expect(order2.status).toBe('COMPLETE');
    expect(order1.status).toBe('COMPLETE');
    expect(bot.status).toBe('IDLE');
  });
});
```

---

## 8. Performance Specifications

### 8.1 Timing Requirements
- **Order Creation**: < 1ms
- **Bot Addition**: < 5ms
- **Bot Removal**: < 10ms (including cleanup)
- **Queue Operations**: < 1ms
- **Status Queries**: < 5ms
- **Order Processing**: Exactly 10 seconds

### 8.2 Memory Management
```javascript
class MemoryManager {
  static cleanupCompletedOrders(systemState, maxCompleted = 1000) {
    if (systemState.completedOrders.length > maxCompleted) {
      // Keep only the most recent completed orders
      systemState.completedOrders = systemState.completedOrders
        .slice(-maxCompleted);
    }
  }

  static getMemoryUsage() {
    const usage = process.memoryUsage();
    return {
      heapUsed: Math.round(usage.heapUsed / 1024 / 1024),
      heapTotal: Math.round(usage.heapTotal / 1024 / 1024),
      external: Math.round(usage.external / 1024 / 1024)
    };
  }
}
```

---

## 9. Deployment Configuration

### 9.1 Package.json Configuration
```json
{
  "name": "mcdonalds-order-management",
  "version": "1.0.0",
  "description": "Automated cooking bot order management system",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "test": "jest",
    "build": "echo 'No build step required for Node.js'",
    "lint": "eslint src/",
    "coverage": "jest --coverage"
  },
  "dependencies": {
    "readline": "^1.3.0"
  },
  "devDependencies": {
    "jest": "^29.0.0",
    "eslint": "^8.0.0"
  },
  "engines": {
    "node": ">=16.0.0"
  }
}
```

### 9.2 GitHub Actions Compatibility
```javascript
// Environment detection
class EnvironmentManager {
  static isGitHubActions() {
    return process.env.GITHUB_ACTIONS === 'true';
  }

  static getExecutionMode() {
    if (this.isGitHubActions()) {
      return 'batch'; // Non-interactive mode
    }
    return 'interactive'; // Interactive CLI mode
  }

  static configureForEnvironment() {
    if (this.isGitHubActions()) {
      // Disable interactive features
      process.stdin.setRawMode = () => {};
      // Set shorter timeouts for faster CI
      return { processingTime: 1000 }; // 1 second for testing
    }
    return { processingTime: 10000 }; // 10 seconds for demo
  }
}
```

---

## 10. File Structure

### 10.1 Project Organization
```
src/
├── index.js              # Main entry point
├── models/
│   ├── Order.js          # Order model
│   ├── Bot.js            # Bot model
│   └── SystemState.js    # System state management
├── managers/
│   ├── OrderManager.js   # Order lifecycle management
│   ├── BotManager.js     # Bot lifecycle management
│   └── QueueManager.js   # Priority queue implementation
├── engines/
│   ├── ProcessingEngine.js # Order processing logic
│   └── AssignmentEngine.js # Bot assignment logic
├── interfaces/
│   └── CLIInterface.js   # Command-line interface
├── utils/
│   ├── OutputFormatter.js # Output formatting utilities
│   ├── ErrorHandler.js   # Error handling utilities
│   └── Logger.js         # Logging utilities
└── config/
    └── constants.js      # System constants

tests/
├── unit/
│   ├── models/          # Model unit tests
│   ├── managers/        # Manager unit tests
│   └── engines/         # Engine unit tests
├── integration/
│   └── workflow.test.js # End-to-end tests
└── fixtures/
    └── testData.js      # Test data and mocks
```

### 10.2 Configuration Management
```javascript
// config/constants.js
module.exports = {
  PROCESSING_TIME: process.env.NODE_ENV === 'test' ? 100 : 10000,
  MAX_ORDERS: 1000,
  MAX_BOTS: 100,
  OUTPUT_FILE: 'result.txt',
  LOG_LEVEL: process.env.LOG_LEVEL || 'info',
  TIMESTAMP_FORMAT: 'HH:MM:SS'
};
```

---

This technical specification provides the detailed implementation roadmap for building the McDonald's order management system as a Node.js CLI application, ensuring all requirements are met while maintaining clean, scalable, and testable code architecture.
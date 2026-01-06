# Online Shopping System - Data Structures & Algorithms

A comprehensive C++ console application demonstrating real-world implementation of various **data structures** and **algorithms** in an e-commerce shopping system context.

## 🎯 Project Overview

This project simulates a complete online shopping ecosystem with three main actors: **Sellers**, **Customers**, and **Delivery Partners**. The system showcases practical applications of fundamental and advanced DSA concepts in a realistic business scenario.

## ✨ Features

### For Sellers
- Register as a seller
- Add products with details (name, category, price, stock)
- View all products by seller
- Monitor all orders in the system

### For Customers
- Browse and search products
- Multiple search methods: 
  - **Substring search** using KMP (Knuth-Morris-Pratt) algorithm
  - **Prefix search** using Trie data structure
- Sort products by price using QuickSort
- Place orders with delivery location selection
- Real-time stock management

### For Delivery Partners
- View pending orders
- Calculate shortest delivery routes using Dijkstra's algorithm
- Process deliveries by priority (shortest distance first) using Min-Heap
- Update order status (Pending → Shipped → Delivered)
- Analyze delivery network using MST algorithms

## 🏗️ Data Structures Implemented

| Data Structure | Application |
|---------------|-------------|
| **Linked List** | Recently viewed product IDs |
| **Stack** | Undo operation history |
| **Queue** | Support ticket management |
| **Binary Search Tree (BST)** | Fast product ID lookup |
| **AVL Tree** | Balanced indexing of order IDs |
| **Trie** | Efficient prefix-based product name search |
| **Min-Heap** | Priority-based delivery processing |
| **Graph** | Delivery location network |
| **Union-Find (Disjoint Set)** | Kruskal's MST implementation |
| **Hash Map** | Seller, customer, and partner registries |

## 🧮 Algorithms Implemented

### Searching
- **KMP (Knuth-Morris-Pratt)** - Substring pattern matching for product search
- **Trie-based Search** - Prefix matching for product names
- **BST Search** - O(log n) product ID validation

### Sorting
- **QuickSort** - Sort products by price

### Graph Algorithms
- **BFS (Breadth-First Search)** - Network traversal
- **DFS (Depth-First Search)** - Network traversal
- **Dijkstra's Algorithm** - Shortest delivery path calculation
- **Prim's Algorithm** - Minimum Spanning Tree for delivery network
- **Kruskal's Algorithm** - Alternative MST implementation with Union-Find

### Tree Algorithms
- **AVL Rotations** - Self-balancing for order indexing
- **BST Insertion/Search** - Product management

## 🗺️ Delivery Network

The system includes a realistic delivery network with 8 locations: 

```
0.  Central Warehouse
1. Downtown Market
2. City Mall
3. Tech Park
4. Airport
5. University Campus
6. Old Town
7. Suburban Hub
```

The network is represented as a weighted graph where edges represent roads and weights represent distances in kilometers.

## 🚀 Getting Started

### Prerequisites
- C++ compiler (C++11 or later)
- Standard Template Library (STL)

### Compilation

```bash
g++ -std=c++11 pgm_code.cpp -o shopping_system
```

### Running the Application

```bash
./shopping_system
```

## 📖 Usage Flow

1. **Main Menu** - Choose your role (Seller/Customer/Delivery Partner)
2. **Role-Specific Menus** - Navigate through available operations
3. **Demonstrate DSA** - Option 4 in main menu shows all data structures in action

### Example Workflow

1. **Seller** adds products to the system
2. **Customer** searches for products using KMP or Trie
3. **Customer** places an order with a delivery location
4. **Delivery Partner** views pending orders
5. **Delivery Partner** calculates shortest path using Dijkstra
6. **Delivery Partner** processes deliveries by priority (Min-Heap)
7. System updates order status throughout the lifecycle

## 🔧 System Architecture

```
ShoppingSystem
├── Data Management
│   ├── products (vector)
│   ├── orders (vector)
│   ├── sellers (map)
│   ├── customers (map)
│   └── deliveryPartners (map)
│
├── Search & Indexing
│   ├── productTrie (Trie)
│   ├── productIdIndex (BST)
│   └── orderIdIndex (AVL Tree)
│
├── Delivery Management
│   ├── deliveryGraph (Graph)
│   ├── deliveryPriority (Min-Heap)
│   └── locations (vector)
│
└── Algorithms
    ├── StringSearch (KMP)
    ├── Sorting (QuickSort)
    └── Graph (BFS, DFS, Dijkstra, Prim, Kruskal)
```

## 📊 Time Complexity Analysis

| Operation | Data Structure | Time Complexity |
|-----------|---------------|-----------------|
| Product ID lookup | BST | O(log n) |
| Prefix search | Trie | O(m) where m = prefix length |
| Substring search | KMP | O(n + m) |
| Sort by price | QuickSort | O(n log n) average |
| Shortest path | Dijkstra | O((V + E) log V) |
| MST | Prim/Kruskal | O(E log V) |
| Next delivery | Min-Heap extract | O(log n) |

## 🎓 Learning Outcomes

This project demonstrates:
- Practical application of DSA in real-world scenarios
- Trade-offs between different data structures
- Integration of multiple algorithms to solve complex problems
- Graph theory applications in logistics
- String processing algorithms
- Self-balancing trees for efficient indexing
- Priority queue applications

## 🤝 Contributing

This is an educational project.  Feel free to:
- Suggest additional features
- Optimize existing algorithms
- Add more data structures
- Improve the UI/UX

## 📝 License

This project is open-source and available for educational purposes.

## 👨‍💻 Author

**Sanskruti-316**

---

**Note**:  This is a console-based application designed for educational purposes to demonstrate DSA concepts in a practical e-commerce context. 

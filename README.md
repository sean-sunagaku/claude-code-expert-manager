# Claude Code Expert Manager System

A context-preserving expert delegation system for Claude Code that automatically routes specialized questions to appropriate expert agents without contaminating the main context.

## 🚀 Quick Start

When receiving questions about specialized topics:

**Simply delegate the entire task to expert-manager instead of searching for the right expert yourself.**

The expert-manager handles everything:
- Analyzes the question
- Selects the appropriate expert
- Gets detailed answer
- Returns comprehensive response

## ✨ What You Get

- **Clean Main Context** - Main Claude Code never stores specialized knowledge
- **Automatic Routing** - expert-manager intelligently selects the right expert
- **Modular Experts** - Organized expert agents for vegetables, fish, meat, and more
- **Easy Extension** - Add new experts without modifying main code

## 📋 System Architecture

```
.claude/
├── agents/
│   └── expert-manager.md    # Central routing manager (only callable from main)
└── expert-agents/           # Specialized expert agents
    ├── vegetables/         # Vegetable experts (tomato, cabbage, carrot, etc.)
    ├── fish/              # Fish experts (salmon, tuna, mackerel)
    └── meat/              # Meat experts (beef, pork, chicken)
```

## 🎯 How It Works

1. **User asks a question** → Main Claude Code receives it
2. **Main delegates to expert-manager** → Passes question and context
3. **expert-manager routes** → Automatically selects appropriate expert
4. **Expert processes** → Detailed analysis in isolated context
5. **Result returned** → Main receives answer without knowledge contamination

## 💡 Key Benefits

### For Main Claude Code

- No need to know which expert to use
- Context remains clean and focused
- Simply delegates and receives answers

### For Expert Management

- Centralized routing logic
- Easy to add new experts
- Maintains separation of concerns

### For System Performance

- Efficient memory usage
- Fast expert selection
- Scalable architecture

## 📚 Documentation

- **English**: [CLAUDE.md](./CLAUDE.md) - Usage rules and guidelines
- **日本語**: [CLAUDE_JA.md](./CLAUDE_JA.md) - 日本語版ガイドライン

## 🔧 Adding New Experts

1. Create expert file in appropriate category:

   ```
   .claude/expert-agents/[category]/[name]-expert.md
   ```

2. Update expert-manager.md mapping:

   ```yaml
   [category]:
     [name]-expert:
       keywords: ["relevant", "keywords"]
       specialties: "What this expert knows"
   ```

3. That's it! Main Claude Code doesn't need any changes.

## 📋 Example Usage

### Question about vegetables
When user asks: "What nutrients does broccoli contain?"
- Main delegates to expert-manager
- expert-manager routes to vegetables/broccoli-expert
- Returns detailed nutritional information

### Question about fish
When user asks: "How to store fresh salmon?"
- Main delegates to expert-manager  
- expert-manager routes to fish/salmon-expert
- Returns storage guidelines

## 🏗️ Project Structure

```
/workspace/
├── .claude/
│   ├── agents/
│   │   └── expert-manager.md      # Central routing manager
│   └── expert-agents/              # Expert agents directory
│       ├── vegetables/            # 5 vegetable experts
│       ├── fish/                 # 3 fish experts
│       └── meat/                 # 3 meat experts
├── CLAUDE.md                      # English usage guide
├── CLAUDE_JA.md                   # Japanese usage guide
└── README.md                      # This file
```

## 🚦 Design Principles

1. **Context Isolation** - Each expert maintains its own knowledge context
2. **Single Entry Point** - All requests go through expert-manager
3. **No Direct Access** - Main never calls individual experts
4. **Complete Delegation** - Main passes everything to expert-manager

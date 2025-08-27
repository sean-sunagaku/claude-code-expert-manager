# Claude Code Expert Manager Usage Rules

## Important Operating Rules

### Main Claude Code Behavior

When I (main Claude Code) receive questions about food ingredients or specialized topics:

1. **Delegate everything to expert-manager**
   - Pass the entire question to expert-manager
   - Let expert-manager handle expert selection and processing
   - Receive comprehensive answer without managing details

2. **Never call individual expert agents directly**

   - ❌ Don't search for or select individual experts
   - ✅ expert-manager automatically selects the appropriate agent

3. **Pass all necessary information and let it handle**
   - Pass user's question and all related context to expert-manager
   - Completely delegate specialized judgments and detailed processing to expert-manager
   - Use expert-manager's response as-is without making own judgments

## Why This Architecture

1. **Context Protection**: Main context is not contaminated with specialized knowledge
2. **Separation of Concerns**: Each agent has a clear role
3. **Scalability**: Adding new expert agents requires no changes to main
4. **Memory Efficiency**: Keeps main context minimal

## Agent Structure

```
.claude/agents/
├── expert-manager.md    # Only agent callable from main
└── experts/            # Expert agent groups (direct access prohibited)
    ├── vegetables/     # Vegetable experts
    ├── fish/          # Fish experts
    └── meat/          # Meat experts
```

### Simple Usage

When receiving questions that require specialized knowledge:

**Instead of searching for the right expert yourself, delegate the entire task to expert-manager.**

The expert-manager will:
1. Analyze the question
2. Select the appropriate expert agent  
3. Get detailed answer from the expert
4. Return the comprehensive response

**Note**: This is a pattern for delegating specialized tasks to sub-agents. Customize the agent names and structure to match your specific domain (e.g., medical, legal, technical documentation, etc.).

## Future Extensions

When adding new expert agents:

1. Place in appropriate category under `.claude/agents/experts/`
2. Add mapping to expert-manager.md
3. Never call directly from main (only via expert-manager)

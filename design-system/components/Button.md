# Button Component

## Usage
```typescript
import Button from '../../components/ui/Button'

// Basic usage
<Button>Primary Button</Button>
<Button variant="outline">Outline Button</Button>

// With icons
<Button>
  <Plus className="h-4 w-4 mr-2" />
  Add Item
</Button>

// Loading state
<Button loading>Processing...</Button>
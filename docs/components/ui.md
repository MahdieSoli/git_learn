# UI Components Documentation

This document provides comprehensive documentation for all UI components used in the Git Learn application.

## Table of Contents

- [Overview](#overview)
- [Component Library](#component-library)
- [Layout Components](#layout-components)
- [Form Components](#form-components)
- [Navigation Components](#navigation-components)
- [Data Display Components](#data-display-components)
- [Feedback Components](#feedback-components)
- [Examples](#examples)

## Overview

The UI component library provides a consistent, accessible, and reusable set of components for building the Git Learn user interface. All components follow design system guidelines and support theming.

## Component Library

### Design System

All components use a consistent design system with:

- **Colors**: Primary, secondary, success, warning, error, and neutral color palettes
- **Typography**: Consistent font families, sizes, and weights
- **Spacing**: 8px base unit system
- **Breakpoints**: Mobile-first responsive design
- **Accessibility**: WCAG 2.1 AA compliance

### Component Props

All components support common props:

```typescript
interface BaseComponentProps {
  className?: string;
  style?: React.CSSProperties;
  'data-testid'?: string;
  id?: string;
  disabled?: boolean;
  children?: React.ReactNode;
}
```

## Layout Components

### `Container`

A responsive container component that centers content and applies max-width constraints.

**Props:**
- `maxWidth` (string): Maximum width ('sm', 'md', 'lg', 'xl', 'full')
- `padding` (string): Padding size ('none', 'sm', 'md', 'lg')
- `centered` (boolean): Whether to center content (default: true)

**Example:**
```jsx
import { Container } from '@git-learn/ui';

function App() {
  return (
    <Container maxWidth="lg" padding="md">
      <h1>Welcome to Git Learn</h1>
      <p>Your content goes here</p>
    </Container>
  );
}
```

### `Grid`

A flexible grid system component.

**Props:**
- `columns` (number): Number of columns (1-12)
- `gap` (string): Gap between items ('sm', 'md', 'lg')
- `alignItems` (string): Vertical alignment ('start', 'center', 'end', 'stretch')
- `justifyContent` (string): Horizontal alignment ('start', 'center', 'end', 'space-between')

**Example:**
```jsx
import { Grid } from '@git-learn/ui';

function Dashboard() {
  return (
    <Grid columns={3} gap="md">
      <Card title="Repositories" />
      <Card title="Progress" />
      <Card title="Activity" />
    </Grid>
  );
}
```

### `Flex`

A flexible box component for layout.

**Props:**
- `direction` (string): Flex direction ('row', 'column', 'row-reverse', 'column-reverse')
- `justify` (string): Justify content ('start', 'center', 'end', 'space-between', 'space-around')
- `align` (string): Align items ('start', 'center', 'end', 'stretch', 'baseline')
- `wrap` (boolean): Whether to wrap items
- `gap` (string): Gap between items

**Example:**
```jsx
import { Flex } from '@git-learn/ui';

function Header() {
  return (
    <Flex justify="space-between" align="center" padding="md">
      <Logo />
      <Navigation />
      <UserMenu />
    </Flex>
  );
}
```

## Form Components

### `Button`

A versatile button component with multiple variants.

**Props:**
- `variant` (string): Button style ('primary', 'secondary', 'outline', 'ghost', 'danger')
- `size` (string): Button size ('sm', 'md', 'lg')
- `loading` (boolean): Shows loading spinner
- `icon` (ReactNode): Icon to display
- `iconPosition` (string): Icon position ('left', 'right')

**Example:**
```jsx
import { Button } from '@git-learn/ui';

function ActionButtons() {
  return (
    <Flex gap="sm">
      <Button variant="primary" onClick={handleSave}>
        Save Changes
      </Button>
      <Button variant="outline" onClick={handleCancel}>
        Cancel
      </Button>
      <Button variant="danger" onClick={handleDelete}>
        Delete
      </Button>
    </Flex>
  );
}
```

### `Input`

A form input component with validation support.

**Props:**
- `type` (string): Input type ('text', 'email', 'password', 'number', 'url')
- `placeholder` (string): Placeholder text
- `value` (string): Input value
- `onChange` (function): Change handler
- `error` (string): Error message
- `label` (string): Input label
- `required` (boolean): Whether field is required
- `disabled` (boolean): Whether input is disabled

**Example:**
```jsx
import { Input } from '@git-learn/ui';

function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});

  return (
    <form onSubmit={handleSubmit}>
      <Input
        type="email"
        label="Email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        error={errors.email}
        required
      />
      <Input
        type="password"
        label="Password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        error={errors.password}
        required
      />
      <Button type="submit" variant="primary">
        Sign In
      </Button>
    </form>
  );
}
```

### `Select`

A dropdown select component.

**Props:**
- `options` (array): Array of option objects `{ value, label }`
- `value` (string): Selected value
- `onChange` (function): Change handler
- `placeholder` (string): Placeholder text
- `multiple` (boolean): Allow multiple selections
- `searchable` (boolean): Enable search functionality

**Example:**
```jsx
import { Select } from '@git-learn/ui';

function RepositorySelector() {
  const [selectedRepo, setSelectedRepo] = useState('');
  
  const options = [
    { value: 'repo1', label: 'My First Repository' },
    { value: 'repo2', label: 'Learning Project' },
    { value: 'repo3', label: 'Git Tutorial' }
  ];

  return (
    <Select
      options={options}
      value={selectedRepo}
      onChange={setSelectedRepo}
      placeholder="Select a repository"
    />
  );
}
```

### `Textarea`

A multi-line text input component.

**Props:**
- `rows` (number): Number of visible rows
- `resize` (string): Resize behavior ('none', 'vertical', 'horizontal', 'both')
- `maxLength` (number): Maximum character count
- `showCount` (boolean): Show character count

**Example:**
```jsx
import { Textarea } from '@git-learn/ui';

function CommitMessage() {
  const [message, setMessage] = useState('');

  return (
    <Textarea
      label="Commit Message"
      value={message}
      onChange={(e) => setMessage(e.target.value)}
      placeholder="Describe your changes..."
      rows={4}
      maxLength={500}
      showCount
    />
  );
}
```

## Navigation Components

### `Navigation`

A responsive navigation component.

**Props:**
- `items` (array): Navigation items `{ label, href, icon }`
- `activeItem` (string): Currently active item
- `variant` (string): Navigation style ('horizontal', 'vertical', 'tabs')
- `collapsible` (boolean): Whether to collapse on mobile

**Example:**
```jsx
import { Navigation } from '@git-learn/ui';

function AppNavigation() {
  const navItems = [
    { label: 'Dashboard', href: '/', icon: 'dashboard' },
    { label: 'Repositories', href: '/repos', icon: 'repo' },
    { label: 'Learn', href: '/learn', icon: 'book' },
    { label: 'Profile', href: '/profile', icon: 'user' }
  ];

  return (
    <Navigation
      items={navItems}
      activeItem={currentPath}
      variant="horizontal"
      collapsible
    />
  );
}
```

### `Breadcrumb`

A breadcrumb navigation component.

**Props:**
- `items` (array): Breadcrumb items `{ label, href }`
- `separator` (string): Separator character (default: '/')

**Example:**
```jsx
import { Breadcrumb } from '@git-learn/ui';

function RepositoryBreadcrumb() {
  const breadcrumbs = [
    { label: 'Repositories', href: '/repos' },
    { label: 'My Project', href: '/repos/my-project' },
    { label: 'src', href: '/repos/my-project/src' }
  ];

  return <Breadcrumb items={breadcrumbs} />;
}
```

### `Pagination`

A pagination component for large datasets.

**Props:**
- `currentPage` (number): Current page number
- `totalPages` (number): Total number of pages
- `onPageChange` (function): Page change handler
- `showSizeChanger` (boolean): Show page size selector
- `pageSizes` (array): Available page sizes

**Example:**
```jsx
import { Pagination } from '@git-learn/ui';

function CommitHistory() {
  const [currentPage, setCurrentPage] = useState(1);
  const totalPages = 25;

  return (
    <Pagination
      currentPage={currentPage}
      totalPages={totalPages}
      onPageChange={setCurrentPage}
      showSizeChanger
      pageSizes={[10, 25, 50, 100]}
    />
  );
}
```

## Data Display Components

### `Card`

A versatile card component for displaying content.

**Props:**
- `title` (string): Card title
- `subtitle` (string): Card subtitle
- `header` (ReactNode): Custom header content
- `footer` (ReactNode): Custom footer content
- `elevation` (number): Shadow elevation (0-5)
- `hoverable` (boolean): Show hover effects
- `clickable` (boolean): Make card clickable

**Example:**
```jsx
import { Card } from '@git-learn/ui';

function RepositoryCard({ repo }) {
  return (
    <Card
      title={repo.name}
      subtitle={repo.description}
      hoverable
      clickable
      onClick={() => navigate(`/repos/${repo.id}`)}
    >
      <Flex justify="space-between" align="center">
        <span>Last commit: {repo.lastCommit}</span>
        <Badge variant="success">{repo.status}</Badge>
      </Flex>
    </Card>
  );
}
```

### `Table`

A data table component with sorting and filtering.

**Props:**
- `columns` (array): Column definitions `{ key, title, sortable, render }`
- `data` (array): Table data
- `sortable` (boolean): Enable sorting
- `filterable` (boolean): Enable filtering
- `selectable` (boolean): Enable row selection
- `pagination` (object): Pagination configuration

**Example:**
```jsx
import { Table } from '@git-learn/ui';

function CommitsTable({ commits }) {
  const columns = [
    { key: 'hash', title: 'Commit', render: (hash) => <code>{hash.slice(0, 7)}</code> },
    { key: 'message', title: 'Message', sortable: true },
    { key: 'author', title: 'Author', sortable: true },
    { key: 'date', title: 'Date', sortable: true, render: (date) => formatDate(date) }
  ];

  return (
    <Table
      columns={columns}
      data={commits}
      sortable
      filterable
      pagination={{ pageSize: 20 }}
    />
  );
}
```

### `Badge`

A badge component for status indicators.

**Props:**
- `variant` (string): Badge style ('default', 'primary', 'success', 'warning', 'error')
- `size` (string): Badge size ('sm', 'md', 'lg')
- `dot` (boolean): Show colored dot

**Example:**
```jsx
import { Badge } from '@git-learn/ui';

function StatusBadge({ status }) {
  const variants = {
    active: 'success',
    inactive: 'default',
    error: 'error',
    pending: 'warning'
  };

  return <Badge variant={variants[status]}>{status}</Badge>;
}
```

### `Progress`

A progress indicator component.

**Props:**
- `value` (number): Progress value (0-100)
- `max` (number): Maximum value (default: 100)
- `variant` (string): Progress style ('line', 'circle')
- `size` (string): Progress size ('sm', 'md', 'lg')
- `showLabel` (boolean): Show percentage label
- `animated` (boolean): Enable animation

**Example:**
```jsx
import { Progress } from '@git-learn/ui';

function LearningProgress({ completed, total }) {
  const percentage = (completed / total) * 100;

  return (
    <Progress
      value={percentage}
      showLabel
      animated
      variant="line"
      size="md"
    />
  );
}
```

## Feedback Components

### `Alert`

A notification component for important messages.

**Props:**
- `type` (string): Alert type ('info', 'success', 'warning', 'error')
- `title` (string): Alert title
- `closable` (boolean): Show close button
- `action` (ReactNode): Action button
- `icon` (ReactNode): Custom icon

**Example:**
```jsx
import { Alert } from '@git-learn/ui';

function NotificationAlert() {
  return (
    <Alert
      type="success"
      title="Repository created successfully!"
      closable
      action={<Button size="sm">View Repository</Button>}
    >
      Your new repository "my-project" has been created and is ready to use.
    </Alert>
  );
}
```

### `Modal`

A modal dialog component.

**Props:**
- `open` (boolean): Whether modal is open
- `onClose` (function): Close handler
- `title` (string): Modal title
- `size` (string): Modal size ('sm', 'md', 'lg', 'xl')
- `closable` (boolean): Show close button
- `maskClosable` (boolean): Close on mask click

**Example:**
```jsx
import { Modal } from '@git-learn/ui';

function CreateRepositoryModal({ open, onClose }) {
  return (
    <Modal
      open={open}
      onClose={onClose}
      title="Create New Repository"
      size="md"
    >
      <form onSubmit={handleSubmit}>
        <Input label="Repository Name" required />
        <Textarea label="Description" rows={3} />
        <Flex gap="sm" justify="end">
          <Button variant="outline" onClick={onClose}>
            Cancel
          </Button>
          <Button type="submit" variant="primary">
            Create Repository
          </Button>
        </Flex>
      </form>
    </Modal>
  );
}
```

### `Tooltip`

A tooltip component for additional information.

**Props:**
- `content` (string|ReactNode): Tooltip content
- `placement` (string): Tooltip placement ('top', 'bottom', 'left', 'right')
- `trigger` (string): Trigger event ('hover', 'click', 'focus')
- `arrow` (boolean): Show arrow pointer

**Example:**
```jsx
import { Tooltip } from '@git-learn/ui';

function HelpIcon() {
  return (
    <Tooltip content="Click to learn more about Git branches">
      <Icon name="help" />
    </Tooltip>
  );
}
```

## Examples

### Complete Dashboard Layout

```jsx
import { Container, Grid, Card, Progress, Badge } from '@git-learn/ui';

function Dashboard() {
  return (
    <Container maxWidth="xl" padding="lg">
      <h1>Dashboard</h1>
      
      <Grid columns={3} gap="lg">
        <Card title="Learning Progress" subtitle="Git Basics Course">
          <Progress value={75} showLabel />
          <p>3 of 4 modules completed</p>
        </Card>
        
        <Card title="Repositories" subtitle="Your projects">
          <Flex justify="space-between" align="center">
            <span>Active repositories</span>
            <Badge variant="success">5</Badge>
          </Flex>
        </Card>
        
        <Card title="Recent Activity" subtitle="Latest commits">
          <ActivityList activities={recentActivity} />
        </Card>
      </Grid>
    </Container>
  );
}
```

### Form with Validation

```jsx
import { Form, Input, Select, Button, Alert } from '@git-learn/ui';

function RepositoryForm() {
  const [formData, setFormData] = useState({
    name: '',
    description: '',
    visibility: 'public',
    template: ''
  });
  const [errors, setErrors] = useState({});
  const [loading, setLoading] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();
    setLoading(true);
    
    try {
      await createRepository(formData);
      setSuccess('Repository created successfully!');
    } catch (error) {
      setErrors(error.validationErrors);
    } finally {
      setLoading(false);
    }
  };

  return (
    <Form onSubmit={handleSubmit}>
      {success && <Alert type="success" title={success} closable />}
      
      <Input
        label="Repository Name"
        value={formData.name}
        onChange={(e) => setFormData({ ...formData, name: e.target.value })}
        error={errors.name}
        required
      />
      
      <Textarea
        label="Description"
        value={formData.description}
        onChange={(e) => setFormData({ ...formData, description: e.target.value })}
        rows={3}
      />
      
      <Select
        label="Visibility"
        options={[
          { value: 'public', label: 'Public' },
          { value: 'private', label: 'Private' }
        ]}
        value={formData.visibility}
        onChange={(value) => setFormData({ ...formData, visibility: value })}
      />
      
      <Button type="submit" variant="primary" loading={loading}>
        Create Repository
      </Button>
    </Form>
  );
}
```

### Responsive Navigation

```jsx
import { Navigation, Breadcrumb, Container } from '@git-learn/ui';

function AppLayout({ children }) {
  const navItems = [
    { label: 'Dashboard', href: '/', icon: 'dashboard' },
    { label: 'Repositories', href: '/repos', icon: 'repo' },
    { label: 'Learn', href: '/learn', icon: 'book' },
    { label: 'Settings', href: '/settings', icon: 'settings' }
  ];

  return (
    <div>
      <Navigation
        items={navItems}
        activeItem={currentPath}
        variant="horizontal"
        collapsible
      />
      
      <Container maxWidth="lg" padding="md">
        <Breadcrumb items={breadcrumbs} />
        {children}
      </Container>
    </div>
  );
}
```

---

**Note**: All components are designed to be accessible, responsive, and consistent with the design system. They support theming and can be customized through CSS custom properties or theme configuration.
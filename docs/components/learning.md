# Learning Module Components Documentation

This document provides comprehensive documentation for learning module components and educational features in the Git Learn application.

## Table of Contents

- [Overview](#overview)
- [Learning Components](#learning-components)
- [Interactive Tutorials](#interactive-tutorials)
- [Progress Tracking](#progress-tracking)
- [Assessment Components](#assessment-components)
- [Examples](#examples)

## Overview

The Learning Module components provide an interactive and engaging way for users to learn Git concepts through hands-on tutorials, assessments, and progress tracking.

## Learning Components

### `LearningModule`

A container component for organizing learning content.

**Props:**
- `title` (string): Module title
- `description` (string): Module description
- `difficulty` (string): Difficulty level ('beginner', 'intermediate', 'advanced')
- `estimatedTime` (number): Estimated completion time in minutes
- `prerequisites` (array): Required modules or skills
- `lessons` (array): Array of lesson objects
- `onComplete` (function): Completion callback

**Example:**
```jsx
import { LearningModule } from '@git-learn/components';

function GitBasicsModule() {
  const lessons = [
    {
      id: 'lesson-1',
      title: 'Introduction to Git',
      type: 'video',
      duration: 10,
      completed: false
    },
    {
      id: 'lesson-2',
      title: 'Creating Your First Repository',
      type: 'interactive',
      duration: 15,
      completed: false
    }
  ];

  return (
    <LearningModule
      title="Git Basics"
      description="Learn the fundamentals of Git version control"
      difficulty="beginner"
      estimatedTime={60}
      prerequisites={[]}
      lessons={lessons}
      onComplete={(moduleId) => console.log(`Module ${moduleId} completed!`)}
    />
  );
}
```

### `LessonCard`

A card component for displaying individual lessons.

**Props:**
- `lesson` (object): Lesson data
- `isActive` (boolean): Whether lesson is currently active
- `isCompleted` (boolean): Whether lesson is completed
- `onClick` (function): Click handler
- `showProgress` (boolean): Show progress indicator

**Example:**
```jsx
import { LessonCard } from '@git-learn/components';

function LessonList({ lessons, currentLesson, completedLessons }) {
  return (
    <div>
      {lessons.map(lesson => (
        <LessonCard
          key={lesson.id}
          lesson={lesson}
          isActive={lesson.id === currentLesson}
          isCompleted={completedLessons.includes(lesson.id)}
          onClick={() => navigateToLesson(lesson.id)}
          showProgress
        />
      ))}
    </div>
  );
}
```

### `VideoPlayer`

A video player component for lesson content.

**Props:**
- `src` (string): Video source URL
- `title` (string): Video title
- `description` (string): Video description
- `duration` (number): Video duration in seconds
- `onProgress` (function): Progress tracking callback
- `onComplete` (function): Completion callback
- `showControls` (boolean): Show video controls
- `autoplay` (boolean): Autoplay video

**Example:**
```jsx
import { VideoPlayer } from '@git-learn/components';

function VideoLesson({ lesson }) {
  const handleProgress = (progress) => {
    // Track user progress
    updateLessonProgress(lesson.id, progress);
  };

  const handleComplete = () => {
    // Mark lesson as completed
    completeLesson(lesson.id);
  };

  return (
    <VideoPlayer
      src={lesson.videoUrl}
      title={lesson.title}
      description={lesson.description}
      duration={lesson.duration}
      onProgress={handleProgress}
      onComplete={handleComplete}
      showControls
    />
  );
}
```

### `CodeEditor`

An interactive code editor for hands-on learning.

**Props:**
- `initialCode` (string): Initial code content
- `language` (string): Programming language ('bash', 'javascript', 'python')
- `theme` (string): Editor theme ('light', 'dark')
- `readOnly` (boolean): Whether editor is read-only
- `onChange` (function): Code change handler
- `onRun` (function): Run code handler
- `showLineNumbers` (boolean): Show line numbers
- `autoComplete` (boolean): Enable autocomplete

**Example:**
```jsx
import { CodeEditor } from '@git-learn/components';

function GitCommandLesson({ lesson }) {
  const [code, setCode] = useState(lesson.initialCode);
  const [output, setOutput] = useState('');

  const handleRun = async (code) => {
    try {
      const result = await executeGitCommand(code);
      setOutput(result);
    } catch (error) {
      setOutput(`Error: ${error.message}`);
    }
  };

  return (
    <div>
      <CodeEditor
        initialCode={code}
        language="bash"
        theme="dark"
        onChange={setCode}
        onRun={handleRun}
        showLineNumbers
        autoComplete
      />
      <div className="output">
        <h4>Output:</h4>
        <pre>{output}</pre>
      </div>
    </div>
  );
}
```

## Interactive Tutorials

### `InteractiveTutorial`

A step-by-step interactive tutorial component.

**Props:**
- `steps` (array): Tutorial steps
- `currentStep` (number): Current step index
- `onStepComplete` (function): Step completion handler
- `onTutorialComplete` (function): Tutorial completion handler
- `allowSkip` (boolean): Allow skipping steps
- `showProgress` (boolean): Show progress bar

**Example:**
```jsx
import { InteractiveTutorial } from '@git-learn/components';

function GitInitTutorial() {
  const [currentStep, setCurrentStep] = useState(0);
  
  const steps = [
    {
      id: 'step-1',
      title: 'Initialize Repository',
      description: 'Create a new Git repository',
      task: 'Run git init in your project directory',
      validation: (input) => input.includes('git init'),
      hint: 'Type "git init" and press Enter'
    },
    {
      id: 'step-2',
      title: 'Add Files',
      description: 'Stage files for commit',
      task: 'Add all files to staging area',
      validation: (input) => input.includes('git add'),
      hint: 'Use "git add ." to add all files'
    }
  ];

  const handleStepComplete = (stepId) => {
    setCurrentStep(currentStep + 1);
  };

  return (
    <InteractiveTutorial
      steps={steps}
      currentStep={currentStep}
      onStepComplete={handleStepComplete}
      onTutorialComplete={() => console.log('Tutorial completed!')}
      allowSkip
      showProgress
    />
  );
}
```

### `CommandLine`

An interactive command line component for Git commands.

**Props:**
- `prompt` (string): Command prompt
- `history` (array): Command history
- `onCommand` (function): Command execution handler
- `autoComplete` (array): Autocomplete suggestions
- `theme` (string): Terminal theme
- `readOnly` (boolean): Read-only mode

**Example:**
```jsx
import { CommandLine } from '@git-learn/components';

function GitTerminal() {
  const [history, setHistory] = useState([]);
  
  const gitCommands = [
    'git init',
    'git add',
    'git commit',
    'git status',
    'git log',
    'git branch',
    'git checkout',
    'git merge'
  ];

  const handleCommand = async (command) => {
    const newHistory = [...history, { command, timestamp: new Date() }];
    setHistory(newHistory);
    
    try {
      const result = await executeCommand(command);
      setHistory([...newHistory, { output: result, timestamp: new Date() }]);
    } catch (error) {
      setHistory([...newHistory, { error: error.message, timestamp: new Date() }]);
    }
  };

  return (
    <CommandLine
      prompt="git-learn $ "
      history={history}
      onCommand={handleCommand}
      autoComplete={gitCommands}
      theme="dark"
    />
  );
}
```

### `FileExplorer`

An interactive file explorer for Git operations.

**Props:**
- `files` (array): File structure
- `selectedFiles` (array): Selected files
- `onFileSelect` (function): File selection handler
- `onFileAction` (function): File action handler
- `showGitStatus` (boolean): Show Git status indicators
- `allowDragDrop` (boolean): Allow drag and drop

**Example:**
```jsx
import { FileExplorer } from '@git-learn/components';

function RepositoryExplorer({ repo }) {
  const [selectedFiles, setSelectedFiles] = useState([]);
  
  const files = [
    {
      name: 'README.md',
      type: 'file',
      status: 'modified',
      path: '/README.md'
    },
    {
      name: 'src',
      type: 'directory',
      children: [
        {
          name: 'main.js',
          type: 'file',
          status: 'untracked',
          path: '/src/main.js'
        }
      ]
    }
  ];

  const handleFileSelect = (file) => {
    setSelectedFiles([...selectedFiles, file]);
  };

  const handleFileAction = (action, file) => {
    switch (action) {
      case 'add':
        executeGitCommand(`git add ${file.path}`);
        break;
      case 'remove':
        executeGitCommand(`git rm ${file.path}`);
        break;
    }
  };

  return (
    <FileExplorer
      files={files}
      selectedFiles={selectedFiles}
      onFileSelect={handleFileSelect}
      onFileAction={handleFileAction}
      showGitStatus
      allowDragDrop
    />
  );
}
```

## Progress Tracking

### `ProgressTracker`

A component for tracking learning progress.

**Props:**
- `modules` (array): Learning modules
- `completedModules` (array): Completed module IDs
- `currentModule` (string): Current module ID
- `onModuleSelect` (function): Module selection handler
- `showDetails` (boolean): Show detailed progress
- `showTimeEstimate` (boolean): Show time estimates

**Example:**
```jsx
import { ProgressTracker } from '@git-learn/components';

function LearningDashboard({ userProgress }) {
  const modules = [
    {
      id: 'git-basics',
      title: 'Git Basics',
      lessons: 5,
      completedLessons: 3,
      estimatedTime: 60
    },
    {
      id: 'git-branching',
      title: 'Git Branching',
      lessons: 4,
      completedLessons: 0,
      estimatedTime: 45
    }
  ];

  return (
    <ProgressTracker
      modules={modules}
      completedModules={userProgress.completedModules}
      currentModule={userProgress.currentModule}
      onModuleSelect={(moduleId) => navigateToModule(moduleId)}
      showDetails
      showTimeEstimate
    />
  );
}
```

### `AchievementBadge`

A component for displaying learning achievements.

**Props:**
- `achievement` (object): Achievement data
- `earned` (boolean): Whether achievement is earned
- `showProgress` (boolean): Show progress towards achievement
- `onClick` (function): Click handler

**Example:**
```jsx
import { AchievementBadge } from '@git-learn/components';

function AchievementsList({ achievements }) {
  return (
    <div>
      {achievements.map(achievement => (
        <AchievementBadge
          key={achievement.id}
          achievement={achievement}
          earned={achievement.earned}
          showProgress
          onClick={() => showAchievementDetails(achievement.id)}
        />
      ))}
    </div>
  );
}
```

## Assessment Components

### `Quiz`

An interactive quiz component for knowledge assessment.

**Props:**
- `questions` (array): Quiz questions
- `onSubmit` (function): Quiz submission handler
- `timeLimit` (number): Time limit in minutes
- `allowReview` (boolean): Allow question review
- `showResults` (boolean): Show results immediately
- `passingScore` (number): Passing score percentage

**Example:**
```jsx
import { Quiz } from '@git-learn/components';

function GitBasicsQuiz() {
  const questions = [
    {
      id: 'q1',
      type: 'multiple-choice',
      question: 'What command initializes a new Git repository?',
      options: ['git start', 'git init', 'git create', 'git new'],
      correctAnswer: 1,
      explanation: 'git init creates a new Git repository in the current directory.'
    },
    {
      id: 'q2',
      type: 'true-false',
      question: 'Git tracks changes to files automatically.',
      correctAnswer: false,
      explanation: 'Git only tracks changes when you explicitly stage and commit them.'
    }
  ];

  const handleSubmit = (answers) => {
    const score = calculateScore(answers, questions);
    if (score >= 80) {
      awardCertificate('git-basics');
    }
  };

  return (
    <Quiz
      questions={questions}
      onSubmit={handleSubmit}
      timeLimit={30}
      allowReview
      showResults
      passingScore={80}
    />
  );
}
```

### `CodeChallenge`

A coding challenge component for practical assessment.

**Props:**
- `challenge` (object): Challenge data
- `onSubmit` (function): Submission handler
- `testCases` (array): Test cases for validation
- `hints` (array): Available hints
- `showSolution` (boolean): Show solution after completion

**Example:**
```jsx
import { CodeChallenge } from '@git-learn/components';

function GitWorkflowChallenge() {
  const challenge = {
    title: 'Complete Git Workflow',
    description: 'Create a repository, add files, and make your first commit',
    tasks: [
      'Initialize a new Git repository',
      'Create a README.md file',
      'Add the file to staging',
      'Commit with a descriptive message'
    ],
    testCases: [
      {
        name: 'Repository exists',
        test: () => checkRepositoryExists(),
        expected: true
      },
      {
        name: 'README.md committed',
        test: () => checkFileCommitted('README.md'),
        expected: true
      }
    ]
  };

  const handleSubmit = async (solution) => {
    const results = await runTestCases(challenge.testCases);
    if (results.every(r => r.passed)) {
      awardBadge('git-workflow-master');
    }
  };

  return (
    <CodeChallenge
      challenge={challenge}
      onSubmit={handleSubmit}
      testCases={challenge.testCases}
      hints={['Use git init to start', 'git add . stages all files']}
      showSolution
    />
  );
}
```

## Examples

### Complete Learning Module

```jsx
import { 
  LearningModule, 
  VideoPlayer, 
  InteractiveTutorial, 
  Quiz,
  ProgressTracker 
} from '@git-learn/components';

function GitBasicsCourse() {
  const [currentLesson, setCurrentLesson] = useState(0);
  const [progress, setProgress] = useState({
    completedLessons: [],
    quizScore: null
  });

  const lessons = [
    {
      id: 'intro',
      title: 'Introduction to Git',
      type: 'video',
      component: <VideoPlayer src="/videos/git-intro.mp4" />
    },
    {
      id: 'first-repo',
      title: 'Your First Repository',
      type: 'interactive',
      component: <InteractiveTutorial steps={repoSteps} />
    },
    {
      id: 'quiz',
      title: 'Knowledge Check',
      type: 'assessment',
      component: <Quiz questions={quizQuestions} />
    }
  ];

  const handleLessonComplete = (lessonId) => {
    setProgress({
      ...progress,
      completedLessons: [...progress.completedLessons, lessonId]
    });
  };

  const handleQuizComplete = (score) => {
    setProgress({
      ...progress,
      quizScore: score
    });
  };

  return (
    <div>
      <ProgressTracker
        modules={[{ id: 'git-basics', lessons }]}
        completedModules={progress.completedLessons.length === lessons.length ? ['git-basics'] : []}
        currentModule="git-basics"
      />
      
      <LearningModule
        title="Git Basics"
        description="Master the fundamentals of Git version control"
        difficulty="beginner"
        estimatedTime={90}
        lessons={lessons}
        onComplete={() => console.log('Course completed!')}
      >
        {lessons[currentLesson]?.component}
      </LearningModule>
    </div>
  );
}
```

### Interactive Git Terminal

```jsx
import { CommandLine, FileExplorer, CodeEditor } from '@git-learn/components';

function GitLearningEnvironment() {
  const [terminalHistory, setTerminalHistory] = useState([]);
  const [fileStructure, setFileStructure] = useState([]);
  const [currentFile, setCurrentFile] = useState(null);

  const handleCommand = async (command) => {
    const result = await executeGitCommand(command);
    setTerminalHistory([...terminalHistory, { command, output: result }]);
    
    // Update file structure based on Git status
    const newStructure = await getFileStructure();
    setFileStructure(newStructure);
  };

  const handleFileEdit = async (filePath, content) => {
    await writeFile(filePath, content);
    setCurrentFile({ path: filePath, content });
  };

  return (
    <div className="git-environment">
      <div className="left-panel">
        <FileExplorer
          files={fileStructure}
          onFileSelect={(file) => setCurrentFile(file)}
          showGitStatus
        />
      </div>
      
      <div className="center-panel">
        {currentFile && (
          <CodeEditor
            initialCode={currentFile.content}
            language={getFileLanguage(currentFile.path)}
            onChange={(content) => handleFileEdit(currentFile.path, content)}
          />
        )}
      </div>
      
      <div className="right-panel">
        <CommandLine
          prompt="git $ "
          history={terminalHistory}
          onCommand={handleCommand}
          autoComplete={gitCommands}
          theme="dark"
        />
      </div>
    </div>
  );
}
```

---

**Note**: These learning components are designed to provide an engaging and interactive learning experience. They support various learning styles and provide immediate feedback to help users master Git concepts effectively.
# Interactive Components Documentation

This document provides comprehensive documentation for interactive components and real-time features in the Git Learn application.

## Table of Contents

- [Overview](#overview)
- [Real-time Components](#real-time-components)
- [Collaborative Features](#collaborative-features)
- [Interactive Visualizations](#interactive-visualizations)
- [Gamification Components](#gamification-components)
- [Examples](#examples)

## Overview

Interactive components provide real-time, collaborative, and engaging experiences for users learning Git. These components include live collaboration, interactive visualizations, and gamification elements.

## Real-time Components

### `LiveCollaboration`

A real-time collaborative editing component for Git operations.

**Props:**
- `sessionId` (string): Collaboration session ID
- `participants` (array): List of participants
- `onParticipantJoin` (function): Participant join handler
- `onParticipantLeave` (function): Participant leave handler
- `onContentChange` (function): Content change handler
- `permissions` (object): User permissions

**Example:**
```jsx
import { LiveCollaboration } from '@git-learn/components';

function CollaborativeRepository({ repoId }) {
  const [participants, setParticipants] = useState([]);
  const [content, setContent] = useState('');

  const handleParticipantJoin = (user) => {
    setParticipants([...participants, user]);
  };

  const handleContentChange = (newContent, userId) => {
    setContent(newContent);
    // Sync changes to other participants
  };

  return (
    <LiveCollaboration
      sessionId={`repo-${repoId}`}
      participants={participants}
      onParticipantJoin={handleParticipantJoin}
      onParticipantLeave={(user) => setParticipants(participants.filter(p => p.id !== user.id))}
      onContentChange={handleContentChange}
      permissions={{
        canEdit: true,
        canCommit: true,
        canPush: false
      }}
    >
      <RepositoryEditor content={content} />
    </LiveCollaboration>
  );
}
```

### `RealTimeTerminal`

A real-time terminal component for collaborative Git operations.

**Props:**
- `sessionId` (string): Terminal session ID
- `maxParticipants` (number): Maximum number of participants
- `onCommand` (function): Command execution handler
- `onOutput` (function): Output handler
- `readOnly` (boolean): Read-only mode for observers

**Example:**
```jsx
import { RealTimeTerminal } from '@git-learn/components';

function CollaborativeTerminal({ sessionId }) {
  const [output, setOutput] = useState([]);
  const [isActive, setIsActive] = useState(false);

  const handleCommand = async (command, userId) => {
    try {
      const result = await executeGitCommand(command);
      setOutput([...output, { command, result, userId, timestamp: new Date() }]);
    } catch (error) {
      setOutput([...output, { command, error: error.message, userId, timestamp: new Date() }]);
    }
  };

  return (
    <RealTimeTerminal
      sessionId={sessionId}
      maxParticipants={5}
      onCommand={handleCommand}
      onOutput={(output) => setOutput([...output, output])}
      readOnly={!isActive}
    />
  );
}
```

### `LiveChat`

A real-time chat component for learning discussions.

**Props:**
- `channelId` (string): Chat channel ID
- `messages` (array): Chat messages
- `onMessageSend` (function): Message send handler
- `onTyping` (function): Typing indicator handler
- `moderation` (object): Chat moderation settings

**Example:**
```jsx
import { LiveChat } from '@git-learn/components';

function LearningChat({ lessonId }) {
  const [messages, setMessages] = useState([]);
  const [isTyping, setIsTyping] = useState(false);

  const handleMessageSend = (message) => {
    setMessages([...messages, { ...message, timestamp: new Date() }]);
  };

  return (
    <LiveChat
      channelId={`lesson-${lessonId}`}
      messages={messages}
      onMessageSend={handleMessageSend}
      onTyping={setIsTyping}
      moderation={{
        profanityFilter: true,
        spamProtection: true,
        maxMessageLength: 500
      }}
    />
  );
}
```

## Collaborative Features

### `SharedWorkspace`

A shared workspace component for collaborative learning.

**Props:**
- `workspaceId` (string): Workspace ID
- `files` (array): Workspace files
- `participants` (array): Workspace participants
- `onFileChange` (function): File change handler
- `onParticipantAction` (function): Participant action handler

**Example:**
```jsx
import { SharedWorkspace } from '@git-learn/components';

function CollaborativeWorkspace({ workspaceId }) {
  const [files, setFiles] = useState([]);
  const [participants, setParticipants] = useState([]);

  const handleFileChange = (filePath, content, userId) => {
    setFiles(files.map(file => 
      file.path === filePath 
        ? { ...file, content, lastModified: new Date(), modifiedBy: userId }
        : file
    ));
  };

  return (
    <SharedWorkspace
      workspaceId={workspaceId}
      files={files}
      participants={participants}
      onFileChange={handleFileChange}
      onParticipantAction={(action, userId) => {
        console.log(`${userId} performed ${action}`);
      }}
    />
  );
}
```

### `PeerReview`

A peer review component for collaborative learning assessment.

**Props:**
- `reviewId` (string): Review session ID
- `submission` (object): Submission to review
- `reviewers` (array): List of reviewers
- `onReviewSubmit` (function): Review submission handler
- `criteria` (array): Review criteria

**Example:**
```jsx
import { PeerReview } from '@git-learn/components';

function CodeReview({ submissionId }) {
  const [reviews, setReviews] = useState([]);
  
  const criteria = [
    { id: 'code-quality', label: 'Code Quality', weight: 0.3 },
    { id: 'git-practices', label: 'Git Practices', weight: 0.4 },
    { id: 'documentation', label: 'Documentation', weight: 0.3 }
  ];

  const handleReviewSubmit = (review) => {
    setReviews([...reviews, { ...review, timestamp: new Date() }]);
  };

  return (
    <PeerReview
      reviewId={submissionId}
      submission={submission}
      reviewers={reviewers}
      onReviewSubmit={handleReviewSubmit}
      criteria={criteria}
    />
  );
}
```

## Interactive Visualizations

### `GitGraph`

An interactive Git commit graph visualization.

**Props:**
- `commits` (array): Commit data
- `branches` (array): Branch information
- `onCommitSelect` (function): Commit selection handler
- `onBranchSelect` (function): Branch selection handler
- `interactive` (boolean): Enable interactions
- `animations` (boolean): Enable animations

**Example:**
```jsx
import { GitGraph } from '@git-learn/components';

function RepositoryGraph({ repoId }) {
  const [commits, setCommits] = useState([]);
  const [selectedCommit, setSelectedCommit] = useState(null);

  const handleCommitSelect = (commit) => {
    setSelectedCommit(commit);
    // Show commit details
  };

  return (
    <div>
      <GitGraph
        commits={commits}
        branches={branches}
        onCommitSelect={handleCommitSelect}
        onBranchSelect={(branch) => console.log('Selected branch:', branch)}
        interactive
        animations
      />
      {selectedCommit && (
        <CommitDetails commit={selectedCommit} />
      )}
    </div>
  );
}
```

### `DiffViewer`

An interactive diff viewer for comparing file changes.

**Props:**
- `oldContent` (string): Original content
- `newContent` (string): New content
- `onLineSelect` (function): Line selection handler
- `onCommentAdd` (function): Comment addition handler
- `comments` (array): Existing comments
- `readOnly` (boolean): Read-only mode

**Example:**
```jsx
import { DiffViewer } from '@git-learn/components';

function InteractiveDiff({ oldFile, newFile }) {
  const [comments, setComments] = useState([]);
  const [selectedLines, setSelectedLines] = useState([]);

  const handleLineSelect = (line) => {
    setSelectedLines([...selectedLines, line]);
  };

  const handleCommentAdd = (comment) => {
    setComments([...comments, { ...comment, timestamp: new Date() }]);
  };

  return (
    <DiffViewer
      oldContent={oldFile.content}
      newContent={newFile.content}
      onLineSelect={handleLineSelect}
      onCommentAdd={handleCommentAdd}
      comments={comments}
      readOnly={false}
    />
  );
}
```

### `TimelineVisualization`

An interactive timeline for Git history visualization.

**Props:**
- `events` (array): Timeline events
- `onEventSelect` (function): Event selection handler
- `onTimeRangeChange` (function): Time range change handler
- `groupBy` (string): Grouping option ('author', 'branch', 'type')
- `filters` (object): Filter options

**Example:**
```jsx
import { TimelineVisualization } from '@git-learn/components';

function GitTimeline({ repoId }) {
  const [events, setEvents] = useState([]);
  const [selectedEvent, setSelectedEvent] = useState(null);

  const handleEventSelect = (event) => {
    setSelectedEvent(event);
  };

  const handleTimeRangeChange = (start, end) => {
    // Filter events by time range
    const filteredEvents = events.filter(event => 
      event.timestamp >= start && event.timestamp <= end
    );
    setEvents(filteredEvents);
  };

  return (
    <TimelineVisualization
      events={events}
      onEventSelect={handleEventSelect}
      onTimeRangeChange={handleTimeRangeChange}
      groupBy="author"
      filters={{
        commitTypes: ['feature', 'bugfix', 'refactor'],
        authors: ['user1', 'user2']
      }}
    />
  );
}
```

## Gamification Components

### `Leaderboard`

A real-time leaderboard component for competitive learning.

**Props:**
- `leaderboardData` (array): Leaderboard entries
- `userRank` (number): Current user's rank
- `onUserClick` (function): User click handler
- `refreshInterval` (number): Refresh interval in seconds
- `categories` (array): Leaderboard categories

**Example:**
```jsx
import { Leaderboard } from '@git-learn/components';

function LearningLeaderboard({ courseId }) {
  const [leaderboardData, setLeaderboardData] = useState([]);
  const [userRank, setUserRank] = useState(null);

  useEffect(() => {
    const fetchLeaderboard = async () => {
      const data = await getLeaderboardData(courseId);
      setLeaderboardData(data.entries);
      setUserRank(data.userRank);
    };

    fetchLeaderboard();
    const interval = setInterval(fetchLeaderboard, 30000); // Refresh every 30 seconds

    return () => clearInterval(interval);
  }, [courseId]);

  return (
    <Leaderboard
      leaderboardData={leaderboardData}
      userRank={userRank}
      onUserClick={(userId) => navigateToUserProfile(userId)}
      refreshInterval={30}
      categories={['commits', 'lessons', 'achievements']}
    />
  );
}
```

### `AchievementSystem`

An interactive achievement system component.

**Props:**
- `achievements` (array): Available achievements
- `userAchievements` (array): User's earned achievements
- `onAchievementEarned` (function): Achievement earned handler
- `showProgress` (boolean): Show progress towards achievements
- `notifications` (boolean): Show achievement notifications

**Example:**
```jsx
import { AchievementSystem } from '@git-learn/components';

function UserAchievements({ userId }) {
  const [achievements, setAchievements] = useState([]);
  const [userAchievements, setUserAchievements] = useState([]);

  const handleAchievementEarned = (achievement) => {
    setUserAchievements([...userAchievements, achievement]);
    // Show notification
    showNotification(`Achievement unlocked: ${achievement.title}!`);
  };

  return (
    <AchievementSystem
      achievements={achievements}
      userAchievements={userAchievements}
      onAchievementEarned={handleAchievementEarned}
      showProgress
      notifications
    />
  );
}
```

### `ChallengeMode`

An interactive challenge mode component for competitive learning.

**Props:**
- `challenges` (array): Available challenges
- `activeChallenge` (object): Currently active challenge
- `onChallengeStart` (function): Challenge start handler
- `onChallengeComplete` (function): Challenge completion handler
- `timeLimit` (number): Challenge time limit

**Example:**
```jsx
import { ChallengeMode } from '@git-learn/components';

function GitChallenge({ challengeId }) {
  const [challenges, setChallenges] = useState([]);
  const [activeChallenge, setActiveChallenge] = useState(null);

  const handleChallengeStart = (challenge) => {
    setActiveChallenge(challenge);
    startTimer(challenge.timeLimit);
  };

  const handleChallengeComplete = (result) => {
    setActiveChallenge(null);
    // Award points and update leaderboard
    awardPoints(result.score);
  };

  return (
    <ChallengeMode
      challenges={challenges}
      activeChallenge={activeChallenge}
      onChallengeStart={handleChallengeStart}
      onChallengeComplete={handleChallengeComplete}
      timeLimit={300} // 5 minutes
    />
  );
}
```

## Examples

### Complete Interactive Learning Session

```jsx
import { 
  LiveCollaboration, 
  RealTimeTerminal, 
  LiveChat,
  GitGraph,
  Leaderboard 
} from '@git-learn/components';

function InteractiveLearningSession({ sessionId, lessonId }) {
  const [participants, setParticipants] = useState([]);
  const [terminalOutput, setTerminalOutput] = useState([]);
  const [chatMessages, setChatMessages] = useState([]);
  const [commits, setCommits] = useState([]);

  return (
    <div className="interactive-session">
      <div className="main-content">
        <LiveCollaboration
          sessionId={sessionId}
          participants={participants}
          onParticipantJoin={(user) => setParticipants([...participants, user])}
        >
          <RepositoryEditor />
        </LiveCollaboration>
        
        <RealTimeTerminal
          sessionId={`terminal-${sessionId}`}
          onCommand={handleCommand}
          onOutput={(output) => setTerminalOutput([...terminalOutput, output])}
        />
      </div>
      
      <div className="sidebar">
        <GitGraph
          commits={commits}
          onCommitSelect={handleCommitSelect}
          interactive
          animations
        />
        
        <LiveChat
          channelId={`lesson-${lessonId}`}
          messages={chatMessages}
          onMessageSend={(message) => setChatMessages([...chatMessages, message])}
        />
        
        <Leaderboard
          leaderboardData={leaderboardData}
          userRank={userRank}
          refreshInterval={30}
        />
      </div>
    </div>
  );
}
```

### Collaborative Code Review

```jsx
import { 
  SharedWorkspace, 
  PeerReview, 
  DiffViewer,
  LiveChat 
} from '@git-learn/components';

function CollaborativeCodeReview({ reviewId }) {
  const [workspace, setWorkspace] = useState({ files: [], participants: [] });
  const [reviews, setReviews] = useState([]);
  const [selectedDiff, setSelectedDiff] = useState(null);

  return (
    <div className="code-review">
      <SharedWorkspace
        workspaceId={reviewId}
        files={workspace.files}
        participants={workspace.participants}
        onFileChange={handleFileChange}
      />
      
      {selectedDiff && (
        <DiffViewer
          oldContent={selectedDiff.oldContent}
          newContent={selectedDiff.newContent}
          onCommentAdd={handleCommentAdd}
          comments={selectedDiff.comments}
        />
      )}
      
      <PeerReview
        reviewId={reviewId}
        submission={submission}
        reviewers={reviewers}
        onReviewSubmit={handleReviewSubmit}
        criteria={reviewCriteria}
      />
      
      <LiveChat
        channelId={`review-${reviewId}`}
        messages={chatMessages}
        onMessageSend={handleMessageSend}
      />
    </div>
  );
}
```

### Gamified Learning Experience

```jsx
import { 
  ChallengeMode, 
  AchievementSystem, 
  Leaderboard,
  TimelineVisualization 
} from '@git-learn/components';

function GamifiedLearning({ courseId, userId }) {
  const [challenges, setChallenges] = useState([]);
  const [achievements, setAchievements] = useState([]);
  const [learningEvents, setLearningEvents] = useState([]);

  return (
    <div className="gamified-learning">
      <div className="challenges-section">
        <ChallengeMode
          challenges={challenges}
          onChallengeStart={handleChallengeStart}
          onChallengeComplete={handleChallengeComplete}
        />
      </div>
      
      <div className="achievements-section">
        <AchievementSystem
          achievements={achievements}
          userAchievements={userAchievements}
          onAchievementEarned={handleAchievementEarned}
          showProgress
          notifications
        />
      </div>
      
      <div className="leaderboard-section">
        <Leaderboard
          leaderboardData={leaderboardData}
          userRank={userRank}
          categories={['points', 'streak', 'accuracy']}
        />
      </div>
      
      <div className="timeline-section">
        <TimelineVisualization
          events={learningEvents}
          onEventSelect={handleEventSelect}
          groupBy="type"
        />
      </div>
    </div>
  );
}
```

---

**Note**: These interactive components provide engaging and collaborative learning experiences. They support real-time updates, user interactions, and gamification elements to enhance the learning process.
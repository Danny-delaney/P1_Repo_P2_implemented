<script lang="ts">
  import { onMount } from 'svelte';
  import { tick } from 'svelte';
  import UnifiedChecklist from '$lib/components/UnifiedChecklist.svelte';
  import { checklistStore } from '$lib/stores/checklist';
  import { availableTreesStore } from '$lib/stores/taskStore';
  import TutorialPopup from '$lib/components/TutorialPopup.svelte';
  import StudyTaskBurndown from '@c00286125/study-task-burndown';

  interface SubTask {
    id: number;
    title: string;
    status: string; // "To-Do" | "In Progress" | "Done"
    completedDate?: string | null;
  }

  interface TaskData { 
    id: number; 
    title: string; 
    color: string;
    startDate: string;
    dueDate: string;
    status: string;
    notes: string;
    subTasks: SubTask[];
  }

  let tasks: TaskData[] = [
    { 
      id: 1, 
      title: 'VPX', 
      color: '#FFD700',
      startDate: '01/11',
      dueDate: '05/12',
      status: 'In Progress',
      notes: '',
      subTasks: [
        { id: 101, title: 'Presentation',  status: 'Done',   completedDate: '2025-03-01' },
        { id: 102, title: 'Rough Videos',  status: 'To-Do', completedDate: null },
        { id: 103, title: 'Final Videos',  status: 'To-Do', completedDate: null }
      ]
    },
    { 
      id: 2, 
      title: 'Design', 
      color: '#00FFFF',
      startDate: '10/11',
      dueDate: '20/12',
      status: 'In Progress',
      notes: '',
      subTasks: [
        { id: 201, title: 'Research',           status: 'Done',     completedDate: '2025-03-02' },
        { id: 202, title: 'Wireframes',         status: 'In Progress', completedDate: null },
        { id: 203, title: 'High Fidelity Mockups', status: 'To-Do', completedDate: null }
      ]
    },
    { 
      id: 3, 
      title: 'Research Project', 
      color: '#90EE90',
      startDate: '15/11',
      dueDate: '30/12',
      status: 'In Progress',
      notes: '',
      subTasks: []
    }
  ];

  // ---------- Burndown data derived from the board ----------

  type BurndownSubtask = { completedDate: string | null };
  type BurndownTask = { title: string; subtasksNum: number; subtasks: BurndownSubtask[]; dueDate: string };

  let burndownStartDate = '2025-03-01';
  let burndownDueDate = '2025-03-07';
  let burndownTasks: BurndownTask[] = [];

  function toISODate(date: Date): string {
    return date.toISOString().slice(0, 10);
  }

  // Automatically set burndownStartDate / burndownDueDate based on tasks' completedDate values
  function recomputeBurndownRangeFromTasks() {
    const allDates: Date[] = [];

    for (const task of tasks) {
      for (const st of task.subTasks) {
        if (st.completedDate) {
          const d = new Date(st.completedDate);
          if (!isNaN(d.getTime())) {
            allDates.push(d);
          }
        }
      }
    }

    // If we have no completed dates, fall back to default window
    if (allDates.length === 0) {
      const today = new Date();
      const end = new Date();
      end.setDate(today.getDate() + 6);

      burndownStartDate = toISODate(today);
      burndownDueDate = toISODate(end);
    } else {
      // Use min & max completed dates
      let min = allDates[0];
      let max = allDates[0];

      for (const d of allDates) {
        if (d < min) min = d;
        if (d > max) max = d;
      }

      const diffTime = Math.abs(max.getTime() - min.getTime());
      const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));

      // Expand the window slightly around the min & max
      const start = new Date(min);
      start.setDate(min.getDate() - 1);

      const end = new Date(max);

      // Ensure at least 7 days window
      if (diffDays < 6) {
        end.setDate(min.getDate() + 6);
      }

      burndownStartDate = toISODate(min);
      burndownDueDate = toISODate(end);
    }
  }

  // Whenever `tasks` or the burndown dates change, recompute chart data
  $: burndownTasks = tasks.map((task) => {
    // Use subtasks if present; otherwise treat whole task as a single subtask
    const subtasks = task.subTasks.length > 0
      ? task.subTasks
      : [{
          id: -1,
          title: task.title,
          status: task.status,
          completedDate: task.status === 'Completed' ? burndownStartDate : null
        }];

    const total = subtasks.length;

    const bdSubtasks: BurndownSubtask[] = subtasks.map((s) => ({
      completedDate: s.completedDate ?? null
    }));

    return {
      title: task.title,
      subtasksNum: total,
      subtasks: bdSubtasks,
      dueDate: burndownDueDate
    };
  });

  // ----------------------------------------------------------

  let nextTaskId = 4;
  let nextSubTaskId = 104;

  let showTaskModal = false;
  let modalTask: TaskData = {
    id: 0,
    title: '',
    color: '#FFD700',
    startDate: '',
    dueDate: '',
    status: 'To-Do',
    notes: '',
    subTasks: []
  };

  let editingTask = false;

  function openCreateTaskModal() {
    editingTask = false;
    modalTask = {
      id: nextTaskId,
      title: '',
      color: '#FFD700',
      startDate: '',
      dueDate: '',
      status: 'To-Do',
      notes: '',
      subTasks: []
    };
    showTaskModal = true;
  }

  function openEditTaskModal(task: TaskData) {
    editingTask = true;
    modalTask = structuredClone(task);
    showTaskModal = true;
  }

  function saveTask() {
    if (!modalTask.title.trim()) {
      alert('Task title is required.');
      return;
    }

    if (editingTask) {
      tasks = tasks.map((task) => (task.id === modalTask.id ? modalTask : task));
    } else {
      tasks = [...tasks, modalTask];
      nextTaskId += 1;
    }

    saveTasksToStorage();
    recomputeBurndownRangeFromTasks();
    showTaskModal = false;
  }

  function openDeleteConfirm(task: TaskData) {
    taskToDelete = task;
    showDeleteConfirm = true;
  }

  function deleteTask() {
    if (taskToDelete) {
      tasks = tasks.filter((t) => t.id !== taskToDelete!.id);
      taskToDelete = null;
      saveTasksToStorage();
      recomputeBurndownRangeFromTasks();
      showDeleteConfirm = false;
    }
  }

  function addSubTaskToTask(taskId: number, title: string) {
    if (!title.trim()) return;

    tasks = tasks.map((task) => {
      if (task.id === taskId) {
        const newSub: SubTask = {
          id: nextSubTaskId++,
          title,
          status: 'To-Do',
          completedDate: null
        };
        return {
          ...task,
          subTasks: [...task.subTasks, newSub]
        };
      }
      return task;
    });

    saveTasksToStorage();
    recomputeBurndownRangeFromTasks();
  }

  function toggleSubTaskStatus(taskId: number, subTaskId: number) {
    const todayISO = new Date().toISOString().slice(0, 10);

    tasks = tasks.map((task) => {
      if (task.id === taskId) {
        const updatedSubTasks = task.subTasks.map((subTask) => {
          if (subTask.id === subTaskId) {
            if (subTask.status === 'Done') {
              return { ...subTask, status: 'To-Do', completedDate: null };
            } else {
              return { ...subTask, status: 'Done', completedDate: todayISO };
            }
          }
          return subTask;
        });

        const allDone = updatedSubTasks.length > 0 && updatedSubTasks.every((st) => st.status === 'Done');
        const updatedStatus = allDone ? 'Completed' : task.status;

        return {
          ...task,
          subTasks: updatedSubTasks,
          status: updatedStatus
        };
      }
      return task;
    });

    saveTasksToStorage();
    recomputeBurndownRangeFromTasks();
  }

  function toggleTaskCompletion(taskId: number) {
    const todayISO = new Date().toISOString().slice(0, 10);

    tasks = tasks.map((task) => {
      if (task.id === taskId) {
        const newStatus = task.status === 'Completed' ? 'In Progress' : 'Completed';
        const updatedSubTasks = task.subTasks.map((subTask) => ({
          ...subTask,
          status: newStatus === 'Completed' ? 'Done' : 'To-Do',
          completedDate: newStatus === 'Completed' ? todayISO : null
        }));
        return {
          ...task,
          status: newStatus,
          subTasks: updatedSubTasks
        };
      }
      return task;
    });

    saveTasksToStorage();
    recomputeBurndownRangeFromTasks();
  }

  // Local storage helpers (keeping your existing logic)

  const LOCAL_STORAGE_KEY = 'student_task_board_v1';

  function saveTasksToStorage() {
    const data = JSON.stringify(tasks);
    localStorage.setItem(LOCAL_STORAGE_KEY, data);
  }

  function loadTasksFromStorage() {
    const data = localStorage.getItem(LOCAL_STORAGE_KEY);
    if (data) {
      try {
        const parsed: TaskData[] = JSON.parse(data);
        tasks = parsed;
      } catch (error) {
        console.error('Failed to parse tasks from localStorage', error);
      }
    }
  }

  onMount(() => {
    loadTasksFromStorage();
    // Set burndown dates based on whatever tasks we now have (default or saved)
    recomputeBurndownRangeFromTasks();

    const unsubscribe = checklistStore.subscribe((value) => {
      if (value.completed) {
        // Example: show some message or adapt tasks
      }
    });

    return () => {
      unsubscribe();
    };
  });

  // Tutorial logic and popup handling

  let tutorialComponent: TutorialPopup | null = null;

  const tutorialSteps = [
    {
      title: "Welcome to Your Tasks!",
      message: "This is your main task board. Here you can view all your tasks and organize your work.",
      position: "center"
    },
    {
      title: "Add New Tasks",
      message: "Click the '+ Add Task' button to create a new task with dates, status, and color coding.",
      position: "top-right"
    },
    {
      title: "Track Progress",
      message: "Use the checkboxes and status dropdowns to move tasks through 'To-Do', 'In Progress', and 'Completed'.",
      position: "left"
    },
    {
      title: "Burndown Chart",
      message: "The burndown chart visualizes your progress over time. Aim to keep your actual progress line close to the ideal line!",
      position: "bottom"
    }
  ];

  function startTutorial() {
    if (tutorialComponent) {
      tutorialComponent.startTutorial();
    }
  }

  // Welcome popup state
  let showWelcomePopup = true;
  let agreedToTest = false;

  let showPopup = false;
  let popupMessage = '';

  let showSubTaskModal = false;
  let currentTaskForSubTask: TaskData | null = null;

  let showDeleteConfirm = false;
  let taskToDelete: TaskData | null = null;

  function closeWelcomePopup() {
    if (agreedToTest) {
      showPopup = true;
      popupMessage = 'Thanks for helping out with the test!';
    }
    showWelcomePopup = false;
  }

  function closePopup() {
    showPopup = false;
  }

  function openSubTaskModal(task: TaskData) {
    currentTaskForSubTask = task;
    showSubTaskModal = true;
  }

  function closeSubTaskModal() {
    showSubTaskModal = false;
    currentTaskForSubTask = null;
  }

  let newSubTaskTitle = '';

  function addSubTaskFromModal() {
    if (currentTaskForSubTask && newSubTaskTitle.trim()) {
      addSubTaskToTask(currentTaskForSubTask.id, newSubTaskTitle);
      newSubTaskTitle = '';
      closeSubTaskModal();
    }
  }

  // Color options for tasks
  const colorOptions = ['#FFD700', '#00FFFF', '#90EE90', '#FFB6C1', '#FFA500', '#9370DB', '#FF4500'];

</script>

<svelte:head>
  <title>Student Task Board</title>
</svelte:head>

<div class="page-container">
  <header class="page-header">
    <h1>Student Task Board</h1>
    <button class="tutorial-btn" on:click={startTutorial}>
      Start Tutorial
    </button>
  </header>

  <main class="content-grid">
    <section class="board-section">
      <div class="board-header">
        <h2>Your Tasks</h2>
        <button class="add-task-btn" on:click={openCreateTaskModal}>
          + Add Task
        </button>
      </div>

      <div class="task-grid">
        {#each tasks as task (task.id)}
          <article class="task-card" style={`border-left: 8px solid ${task.color};`}>
            <div class="task-header">
              <h3>{task.title}</h3>
              <div class="task-controls">
                <button class="icon-button" on:click={() => openEditTaskModal(task)} aria-label="Edit task">
                  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17 3l4 4L7.5 20.5 3 21l.5-4.5L17 3z"/><path d="M15 5l4 4"/></svg>
                </button>
                <button class="icon-button delete" on:click={() => openDeleteConfirm(task)} aria-label="Delete task">
                  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14H6L5 6"/><path d="M10 11v6"/><path d="M14 11v6"/><path d="M9 6V4h6v2"/></svg>
                </button>
              </div>
            </div>

            <div class="task-meta">
              <div class="date-row">
                <span><strong>Start:</strong> {task.startDate}</span>
                <span><strong>Due:</strong> {task.dueDate}</span>
              </div>
              <div class="status-row">
                <label>
                  Status:
                  <select bind:value={task.status} on:change={() => saveTasksToStorage()}>
                    <option value="To-Do">To-Do</option>
                    <option value="In Progress">In Progress</option>
                    <option value="Completed">Completed</option>
                  </select>
                </label>
              </div>
            </div>

            <div class="notes">
              <label>
                Notes:
                <textarea
                  bind:value={task.notes}
                  rows="2"
                  on:change={saveTasksToStorage}
                  placeholder="Add extra details..."
                ></textarea>
              </label>
            </div>

            <div class="subtasks">
              <div class="subtasks-header">
                <h4>Subtasks</h4>
                <button class="small-btn" on:click={() => openSubTaskModal(task)}>
                  + Add Subtask
                </button>
              </div>

              {#if task.subTasks.length === 0}
                <p class="empty-subtasks">No subtasks yet. Add one to break this task down.</p>
              {/if}

              <ul>
                {#each task.subTasks as subTask (subTask.id)}
                  <li class="subtask-item">
                    <label>
                      <input
                        type="checkbox"
                        checked={subTask.status === 'Done'}
                        on:change={() => toggleSubTaskStatus(task.id, subTask.id)}
                      />
                      <span class:done={subTask.status === 'Done'}>{subTask.title}</span>
                    </label>
                    {#if subTask.completedDate}
                      <span class="completed-date">
                        Completed: {subTask.completedDate}
                      </span>
                    {/if}
                  </li>
                {/each}
              </ul>
            </div>

            <div class="task-footer">
              <div
                class="status-pill"
                class:completed={task.status === 'Completed'}
                class:inprogress={task.status === 'In Progress'}
              >
                {task.status}
              </div>

              <div class="toggle-wrapper">
                <div class="toggle-label-row">
                  <svg xmlns="http://www.w3.org/2000/svg" class="icon" viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 3h18v4H3z"/><path d="M6 7v14h12V7"/></svg>
                  <span>Edit Task Details</span>
                </div>
              </div>

              <div class="status-toggle" on:click|stopPropagation>
                <label class="toggle-label">
                  <span>{task.status === 'Completed' ? 'Task Completed' : 'Task in Progress'}</span>
                  <input
                    type="checkbox"
                    checked={task.status === 'Completed'}
                    on:change={() => toggleTaskCompletion(task.id)}
                  />
                  <span class="toggle-slider"></span>
                </label>
              </div>
            </div>
          </article>
        {/each}
      </div>
    </section>

    <section class="checklist-section">
      <h2>Study Checklist</h2>
      <UnifiedChecklist />
    </section>

    <section class="burndown-section">
      <div class="burndown-header-row">
        <h2>Study Burndown</h2>
        <p class="burndown-hint">
          Tracks remaining subtasks over time based on completed dates.
        </p>
      </div>

      <StudyTaskBurndown
        tasks={burndownTasks}
        startDate={burndownStartDate}
      />
    </section>
  </main>

  {#if showWelcomePopup}
    <div class="welcome-popup-backdrop">
      <div class="welcome-popup">
        <h2>Welcome!</h2>
        <p>
          This is a prototype Student Task Board created for coursework. Would you be willing to help test it?
        </p>
        <label class="checkbox-row">
          <input type="checkbox" bind:checked={agreedToTest} />
          <span>Yes, I'm happy to help with the test.</span>
        </label>
        <div class="popup-actions">
          <button class="primary-btn" on:click={closeWelcomePopup}>Continue</button>
        </div>
      </div>
    </div>
  {/if}

  {#if showPopup}
    <div class="toast-popup">
      <p>{popupMessage}</p>
      <button on:click={closePopup}>Close</button>
    </div>
  {/if}

  {#if showTaskModal}
    <div class="modal-overlay" on:click={() => showTaskModal = false} role="button" tabindex="0" aria-label="Close modal">
      <div class="modal" on:click|stopPropagation on:keydown|stopPropagation role="dialog" aria-modal="true">
        <h2>{editingTask ? 'Edit Task' : 'Create Task'}</h2>
        <form on:submit|preventDefault={saveTask}>
          <div class="form-row">
            <label>
              Title
              <input type="text" bind:value={modalTask.title} required />
            </label>
            <label>
              Color
              <select bind:value={modalTask.color}>
                {#each colorOptions as color}
                  <option value={color} style={`background-color: ${color};`}>{color}</option>
                {/each}
              </select>
            </label>
          </div>

          <div class="form-row">
            <label>
              Start Date
              <input type="text" bind:value={modalTask.startDate} placeholder="DD/MM" />
            </label>
            <label>
              Due Date
              <input type="text" bind:value={modalTask.dueDate} placeholder="DD/MM" />
            </label>
          </div>

          <div class="form-row">
            <label>
              Status
              <select bind:value={modalTask.status}>
                <option value="To-Do">To-Do</option>
                <option value="In Progress">In Progress</option>
                <option value="Completed">Completed</option>
              </select>
            </label>
          </div>

          <label>
            Notes
            <textarea rows="3" bind:value={modalTask.notes}></textarea>
          </label>

          <div class="modal-actions">
            <button type="button" class="secondary-btn" on:click={() => showTaskModal = false}>Cancel</button>
            <button type="submit" class="primary-btn">
              {editingTask ? 'Save Changes' : 'Create Task'}
            </button>
          </div>
        </form>
      </div>
    </div>
  {/if}

  {#if showSubTaskModal}
    <div class="modal-overlay" on:click={closeSubTaskModal}>
      <div class="modal" on:click|stopPropagation>
        <h2>Add Subtask for {currentTaskForSubTask?.title}</h2>
        <label>
          Subtask title
          <input type="text" bind:value={newSubTaskTitle} />
        </label>
        <div class="modal-actions">
          <button type="button" class="secondary-btn" on:click={closeSubTaskModal}>Cancel</button>
          <button type="button" class="primary-btn" on:click={addSubTaskFromModal}>Add Subtask</button>
        </div>
      </div>
    </div>
  {/if}

  {#if showDeleteConfirm}
    <div class="modal-overlay" on:click={() => (showDeleteConfirm = false)}>
      <div class="modal" on:click|stopPropagation>
        <h2>Delete Task</h2>
        <p>Are you sure you want to delete "{taskToDelete?.title}"?</p>
        <div class="modal-actions">
          <button type="button" class="secondary-btn" on:click={() => (showDeleteConfirm = false)}>Cancel</button>
          <button type="button" class="primary-btn delete" on:click={deleteTask}>Delete</button>
        </div>
      </div>
    </div>
  {/if}

  <TutorialPopup bind:this={tutorialComponent} {tutorialSteps} />
</div>

<style>
  :global(body) {
    margin: 0;
    font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
    background: #0f172a;
    color: #e5e7eb;
  }

  .page-container {
    min-height: 100vh;
    padding: 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
  }

  .page-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
  }

  .page-header h1 {
    font-size: 1.75rem;
    font-weight: 700;
  }

  .tutorial-btn {
    padding: 0.5rem 1rem;
    border-radius: 9999px;
    border: none;
    background: linear-gradient(135deg, #4f46e5, #6366f1);
    color: white;
    cursor: pointer;
    font-weight: 500;
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    box-shadow: 0 10px 25px rgba(79, 70, 229, 0.35);
    transition: transform 0.1s ease, box-shadow 0.1s ease, filter 0.1s ease;
  }

  .tutorial-btn:hover {
    transform: translateY(-1px);
    box-shadow: 0 14px 30px rgba(79, 70, 229, 0.45);
    filter: brightness(1.05);
  }

  .content-grid {
    display: grid;
    grid-template-columns: minmax(0, 2.2fr) minmax(0, 1.1fr);
    grid-template-rows: auto auto;
    gap: 1.5rem;
    align-items: start;
  }

  .board-section {
    grid-column: 1 / 2;
    grid-row: 1 / 3;
    background: radial-gradient(circle at top left, rgba(56, 189, 248, 0.1), transparent 60%),
                radial-gradient(circle at bottom right, rgba(129, 140, 248, 0.15), transparent 55%);
    border-radius: 1.25rem;
    padding: 1.5rem;
    border: 1px solid rgba(148, 163, 184, 0.35);
    backdrop-filter: blur(12px);
    box-shadow:
      0 18px 45px rgba(15, 23, 42, 0.85),
      0 0 0 1px rgba(15, 23, 42, 0.9);
  }

  .checklist-section,
  .burndown-section {
    background: radial-gradient(circle at top left, rgba(248, 250, 252, 0.04), transparent 60%),
                radial-gradient(circle at bottom right, rgba(148, 163, 184, 0.2), transparent 55%);
    border-radius: 1.25rem;
    padding: 1.25rem;
    border: 1px solid rgba(148, 163, 184, 0.4);
    backdrop-filter: blur(10px);
    box-shadow:
      0 16px 40px rgba(15, 23, 42, 0.85),
      0 0 0 1px rgba(15, 23, 42, 0.9);
  }

  .board-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
  }

  .board-header h2,
  .checklist-section h2,
  .burndown-section h2 {
    font-size: 1.2rem;
    font-weight: 600;
    letter-spacing: 0.03em;
    text-transform: uppercase;
    color: #e5e7eb;
  }

  .add-task-btn {
    padding: 0.4rem 0.9rem;
    border-radius: 9999px;
    border: none;
    background: linear-gradient(135deg, #22c55e, #16a34a);
    color: white;
    cursor: pointer;
    font-weight: 500;
    font-size: 0.9rem;
    box-shadow: 0 10px 25px rgba(22, 163, 74, 0.45);
    transition: transform 0.1s ease, box-shadow 0.1s ease, filter 0.1s ease;
  }

  .add-task-btn:hover {
    transform: translateY(-1px);
    box-shadow: 0 14px 30px rgba(22, 163, 74, 0.6);
    filter: brightness(1.05);
  }

  .task-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1rem;
  }

  .task-card {
    background: rgba(15, 23, 42, 0.92);
    border-radius: 1rem;
    padding: 0.9rem;
    border: 1px solid rgba(148, 163, 184, 0.3);
    display: flex;
    flex-direction: column;
    gap: 0.65rem;
    box-shadow: 0 10px 28px rgba(15, 23, 42, 0.9);
  }

  .task-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .task-header h3 {
    margin: 0;
    font-size: 1rem;
    font-weight: 600;
  }

  .task-controls {
    display: flex;
    gap: 0.35rem;
  }

  .icon-button {
    border: none;
    background: rgba(15, 23, 42, 0.9);
    border-radius: 9999px;
    padding: 0.25rem;
    cursor: pointer;
    color: #cbd5f5;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    transition: background 0.12s ease, transform 0.08s ease, box-shadow 0.12s ease, color 0.12s ease;
  }

  .icon-button:hover {
    background: rgba(51, 65, 85, 0.95);
    transform: translateY(-1px);
    box-shadow: 0 8px 18px rgba(15, 23, 42, 0.9);
  }

  .icon-button.delete {
    color: #fb7185;
  }

  .icon-button.delete:hover {
    background: rgba(127, 29, 29, 0.75);
    color: #fecaca;
  }

  .task-meta {
    font-size: 0.8rem;
    color: #9ca3af;
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
  }

  .date-row,
  .status-row {
    display: flex;
    justify-content: space-between;
    gap: 0.75rem;
  }

  .task-meta select {
    background: rgba(15, 23, 42, 0.95);
    border-radius: 9999px;
    border: 1px solid rgba(148, 163, 184, 0.70);
    color: #e5e7eb;
    padding: 0.15rem 0.5rem;
    font-size: 0.8rem;
  }

  .notes textarea {
    width: 100%;
    margin-top: 0.15rem;
    background: rgba(15, 23, 42, 0.95);
    border-radius: 0.75rem;
    border: 1px solid rgba(148, 163, 184, 0.6);
    color: #e5e7eb;
    padding: 0.35rem 0.5rem;
    font-size: 0.8rem;
    resize: vertical;
  }

  .subtasks {
    background: rgba(15, 23, 42, 0.98);
    border-radius: 0.75rem;
    padding: 0.5rem 0.6rem;
    border: 1px solid rgba(148, 163, 184, 0.4);
  }

  .subtasks-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 0.25rem;
  }

  .subtasks-header h4 {
    margin: 0;
    font-size: 0.85rem;
  }

  .small-btn {
    padding: 0.25rem 0.6rem;
    border-radius: 9999px;
    border: none;
    background: rgba(37, 99, 235, 0.9);
    color: white;
    cursor: pointer;
    font-size: 0.75rem;
    font-weight: 500;
  }

  .small-btn:hover {
    background: rgba(37, 99, 235, 1);
  }

  .empty-subtasks {
    font-size: 0.75rem;
    color: #9ca3af;
    margin: 0.25rem 0 0;
  }

  .subtasks ul {
    list-style: none;
    padding: 0;
    margin: 0.25rem 0 0 0;
  }

  .subtask-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.8rem;
    padding: 0.15rem 0;
  }

  .subtask-item label {
    display: flex;
    align-items: center;
    gap: 0.35rem;
  }

  .subtask-item input[type='checkbox'] {
    transform: scale(0.9);
  }

  .subtask-item span.done {
    text-decoration: line-through;
    color: #6b7280;
  }

  .completed-date {
    font-size: 0.7rem;
    color: #9ca3af;
  }

  .task-footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 0.75rem;
  }

  .status-pill {
    padding: 0.2rem 0.75rem;
    border-radius: 9999px;
    font-size: 0.75rem;
    border: 1px solid rgba(148, 163, 184, 0.9);
    background: rgba(15, 23, 42, 0.95);
    color: #e5e7eb;
  }

  .status-pill.completed {
    border-color: rgba(34, 197, 94, 0.8);
    background: rgba(22, 163, 74, 0.12);
    color: #bbf7d0;
  }

  .status-pill.inprogress {
    border-color: rgba(59, 130, 246, 0.9);
    background: rgba(59, 130, 246, 0.10);
    color: #bfdbfe;
  }

  .toggle-wrapper {
    flex: 1;
    display: flex;
    justify-content: flex-end;
  }

  .toggle-label-row {
    display: inline-flex;
    align-items: center;
    gap: 0.35rem;
    font-size: 0.8rem;
    color: #9ca3af;
  }

  .toggle-label-row .icon {
    opacity: 0.8;
  }

  .status-toggle {
    display: inline-flex;
  }

  .toggle-label {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    cursor: pointer;
    font-size: 0.75rem;
    color: #e5e7eb;
  }

  .toggle-label input {
    display: none;
  }

  .toggle-slider {
    width: 2.2rem;
    height: 1.15rem;
    background: rgba(51, 65, 85, 0.95);
    border-radius: 9999px;
    position: relative;
    box-shadow: inset 0 0 0 1px rgba(15, 23, 42, 0.9);
  }

  .toggle-slider::before {
    content: '';
    position: absolute;
    top: 2px;
    left: 2px;
    width: 0.9rem;
    height: 0.9rem;
    background: #e5e7eb;
    border-radius: 9999px;
    transition: transform 0.15s ease, background 0.15s ease;
  }

  .toggle-label input:checked + .toggle-slider::before {
    transform: translateX(1rem);
    background: #22c55e;
  }

  .checklist-section {
    grid-column: 2 / 3;
    grid-row: 1 / 2;
  }

  .burndown-section {
    grid-column: 2 / 3;
    grid-row: 2 / 3;
  }

  .burndown-header-row {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    margin-bottom: 0.75rem;
  }

  .burndown-hint {
    margin: 0;
    font-size: 0.75rem;
    color: #9ca3af;
    max-width: 230px;
  }

  .welcome-popup-backdrop {
    position: fixed;
    inset: 0;
    background: radial-gradient(circle at top, rgba(15, 23, 42, 0.96), rgba(15, 23, 42, 0.98));
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 50;
  }

  .welcome-popup {
    background: rgba(15, 23, 42, 0.98);
    border-radius: 1.25rem;
    padding: 1.5rem;
    border: 1px solid rgba(148, 163, 184, 0.6);
    max-width: 380px;
    box-shadow: 0 18px 40px rgba(15, 23, 42, 0.95);
  }

  .welcome-popup h2 {
    margin-top: 0;
    margin-bottom: 0.75rem;
  }

  .welcome-popup p {
    font-size: 0.9rem;
    color: #e5e7eb;
  }

  .checkbox-row {
    display: flex;
    align-items: center;
    gap: 0.45rem;
    margin-top: 0.75rem;
    font-size: 0.85rem;
  }

  .popup-actions {
    margin-top: 1rem;
    display: flex;
    justify-content: flex-end;
  }

  .primary-btn,
  .secondary-btn {
    padding: 0.4rem 0.9rem;
    border-radius: 9999px;
    cursor: pointer;
    border: none;
    font-size: 0.85rem;
  }

  .primary-btn {
    background: linear-gradient(135deg, #4f46e5, #6366f1);
    color: #f9fafb;
  }

  .secondary-btn {
    background: rgba(30, 64, 175, 0.2);
    color: #cbd5f5;
    border: 1px solid rgba(148, 163, 184, 0.7);
  }

  .primary-btn.delete {
    background: linear-gradient(135deg, #b91c1c, #ef4444);
  }

  .toast-popup {
    position: fixed;
    bottom: 1.25rem;
    right: 1.25rem;
    background: rgba(15, 23, 42, 0.98);
    border-radius: 9999px;
    padding: 0.7rem 1rem;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    border: 1px solid rgba(148, 163, 184, 0.75);
    font-size: 0.85rem;
    box-shadow: 0 18px 40px rgba(15, 23, 42, 0.95);
  }

  .toast-popup button {
    padding: 0.25rem 0.6rem;
    border-radius: 9999px;
    border: none;
    background: rgba(30, 64, 175, 0.8);
    color: #e5e7eb;
    cursor: pointer;
    font-size: 0.75rem;
  }

  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.85);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 40;
  }

  .modal {
    background: rgba(15, 23, 42, 0.98);
    border-radius: 1.25rem;
    padding: 1.25rem 1.5rem;
    border: 1px solid rgba(148, 163, 184, 0.6);
    max-width: 420px;
    width: 100%;
    box-shadow: 0 18px 40px rgba(15, 23, 42, 0.95);
  }

  .modal h2 {
    margin-top: 0;
    margin-bottom: 0.75rem;
  }

  .modal form {
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
  }

  .form-row {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 0.75rem;
  }

  .modal label {
    font-size: 0.8rem;
    color: #e5e7eb;
    display: flex;
    flex-direction: column;
    gap: 0.2rem;
  }

  .modal input[type='text'],
  .modal select,
  .modal textarea {
    background: rgba(15, 23, 42, 0.95);
    border-radius: 0.75rem;
    border: 1px solid rgba(148, 163, 184, 0.7);
    color: #e5e7eb;
    padding: 0.35rem 0.5rem;
    font-size: 0.8rem;
  }

  .modal textarea {
    resize: vertical;
  }

  .modal-actions {
    display: flex;
    justify-content: flex-end;
    gap: 0.5rem;
    margin-top: 0.75rem;
  }

  @media (max-width: 900px) {
    .content-grid {
      grid-template-columns: minmax(0, 1fr);
      grid-template-rows: auto auto auto;
    }

    .board-section {
      grid-column: 1 / 2;
      grid-row: 1 / 2;
    }

    .checklist-section {
      grid-column: 1 / 2;
      grid-row: 2 / 3;
    }

    .burndown-section {
      grid-column: 1 / 2;
      grid-row: 3 / 4;
    }
  }

  @media (max-width: 640px) {
    .page-container {
      padding: 1rem;
    }

    .task-grid {
      grid-template-columns: minmax(0, 1fr);
    }

    .modal {
      margin: 0 0.75rem;
      width: 95%;
      max-height: 90vh;
    }

    .form-row {
      grid-template-columns: 1fr;
    }

    .burndown-header-row {
      flex-direction: column;
      align-items: flex-start;
    }
  }
</style>

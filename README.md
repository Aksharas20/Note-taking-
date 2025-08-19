# Note-taking-
# Note Taking Application - MERN  Backend Package.json
{
  "name": "notes-backend",
  "version": "1.0.0",
  "description": "Backend for note-taking application",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^8.0.0",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "body-parser": "^1.20.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### 2. server.js

```javascript
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const bodyParser = require('body-parser');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 5000;

// Middleware
app.use(cors());
app.use(bodyParser.json({ limit: '10mb' }));
app.use(bodyParser.urlencoded({ extended: true, limit: '10mb' }));

// MongoDB connection
mongoose.connect(process.env.MONGODB_URI || 'mongodb://localhost:27017/notesapp', {
  useNewUrlParser: true,
  useUnifiedTopology: true,
});

const db = mongoose.connection;
db.on('error', console.error.bind(console, 'MongoDB connection error:'));
db.once('open', () => {
  console.log('Connected to MongoDB');
});

// Routes
app.use('/api/notes', require('./routes/notes'));

app.get('/', (req, res) => {
  res.json({ message: 'Notes API is running!' });
});

app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});
```

### 3. models/Note.js

```javascript
const mongoose = require('mongoose');

const noteSchema = new mongoose.Schema({
  title: {
    type: String,
    required: true,
    trim: true,
    maxlength: 200
  },
  content: {
    type: String,
    required: true
  },
  category: {
    type: String,
    default: 'General',
    trim: true
  },
  tags: [{
    type: String,
    trim: true
  }],
  isPinned: {
    type: Boolean,
    default: false
  },
  isArchived: {
    type: Boolean,
    default: false
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
});

// Update the updatedAt field before saving
noteSchema.pre('save', function(next) {
  this.updatedAt = Date.now();
  next();
});

// Add text index for search functionality
noteSchema.index({ title: 'text', content: 'text' });

module.exports = mongoose.model('Note', noteSchema);
```

### 4. routes/notes.js

```javascript
const express = require('express');
const router = express.Router();
const Note = require('../models/Note');

// GET all notes
router.get('/', async (req, res) => {
  try {
    const { search, category, archived, pinned } = req.query;
    let query = {};

    // Add filters
    if (search) {
      query.$text = { $search: search };
    }
    
    if (category && category !== 'All') {
      query.category = category;
    }
    
    if (archived !== undefined) {
      query.isArchived = archived === 'true';
    }
    
    if (pinned !== undefined) {
      query.isPinned = pinned === 'true';
    }

    const notes = await Note.find(query)
      .sort({ isPinned: -1, updatedAt: -1 });
    
    res.json(notes);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
});

// GET single note
router.get('/:id', async (req, res) => {
  try {
    const note = await Note.findById(req.params.id);
    if (!note) {
      return res.status(404).json({ message: 'Note not found' });
    }
    res.json(note);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
});

// CREATE new note
router.post('/', async (req, res) => {
  try {
    const note = new Note({
      title: req.body.title,
      content: req.body.content,
      category: req.body.category,
      tags: req.body.tags || []
    });
    
    const savedNote = await note.save();
    res.status(201).json(savedNote);
  } catch (error) {
    res.status(400).json({ message: error.message });
  }
});

// UPDATE note
router.put('/:id', async (req, res) => {
  try {
    const note = await Note.findByIdAndUpdate(
      req.params.id,
      { ...req.body, updatedAt: Date.now() },
      { new: true, runValidators: true }
    );
    
    if (!note) {
      return res.status(404).json({ message: 'Note not found' });
    }
    
    res.json(note);
  } catch (error) {
    res.status(400).json({ message: error.message });
  }
});

// DELETE note
router.delete('/:id', async (req, res) => {
  try {
    const note = await Note.findByIdAndDelete(req.params.id);
    if (!note) {
      return res.status(404).json({ message: 'Note not found' });
    }
    res.json({ message: 'Note deleted successfully' });
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
});

// GET all categories
router.get('/meta/categories', async (req, res) => {
  try {
    const categories = await Note.distinct('category');
    res.json(categories);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
});

// GET all tags
router.get('/meta/tags', async (req, res) => {
  try {
    const tags = await Note.distinct('tags');
    res.json(tags);
  } catch (error) {
    res.status(500).json({ message: error.message });
  }
});

module.exports = router;
```

## Frontend Implementation

### 1. Frontend Package.json

```json
{
  "name": "notes-frontend",
  "version": "1.0.0",
  "description": "Frontend for note-taking application",
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-scripts": "5.0.1",
    "axios": "^1.6.0",
    "react-quill": "^2.0.0",
    "quill": "^1.3.7",
    "lucide-react": "^0.294.0"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  },
  "proxy": "http://localhost:5000"
}
```

### 2. src/services/api.js

```javascript
import axios from 'axios';

const API_BASE_URL = process.env.REACT_APP_API_URL || 'http://localhost:5000/api';

const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

export const notesAPI = {
  // Get all notes
  getNotes: (params = {}) => api.get('/notes', { params }),
  
  // Get single note
  getNote: (id) => api.get(`/notes/${id}`),
  
  // Create note
  createNote: (noteData) => api.post('/notes', noteData),
  
  // Update note
  updateNote: (id, noteData) => api.put(`/notes/${id}`, noteData),
  
  // Delete note
  deleteNote: (id) => api.delete(`/notes/${id}`),
  
  // Get categories
  getCategories: () => api.get('/notes/meta/categories'),
  
  // Get tags
  getTags: () => api.get('/notes/meta/tags'),
};

export default api;
```

### 3. src/hooks/useNotes.js

```javascript
import { useState, useEffect, useCallback } from 'react';
import { notesAPI } from '../services/api';

export const useNotes = () => {
  const [notes, setNotes] = useState([]);
  const [categories, setCategories] = useState([]);
  const [tags, setTags] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const fetchNotes = useCallback(async (filters = {}) => {
    setLoading(true);
    setError(null);
    try {
      const response = await notesAPI.getNotes(filters);
      setNotes(response.data);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }, []);

  const fetchMetadata = useCallback(async () => {
    try {
      const [categoriesRes, tagsRes] = await Promise.all([
        notesAPI.getCategories(),
        notesAPI.getTags()
      ]);
      setCategories(categoriesRes.data);
      setTags(tagsRes.data);
    } catch (err) {
      console.error('Failed to fetch metadata:', err);
    }
  }, []);

  const createNote = async (noteData) => {
    try {
      const response = await notesAPI.createNote(noteData);
      setNotes(prev => [response.data, ...prev]);
      await fetchMetadata();
      return response.data;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const updateNote = async (id, noteData) => {
    try {
      const response = await notesAPI.updateNote(id, noteData);
      setNotes(prev => prev.map(note => 
        note._id === id ? response.data : note
      ));
      await fetchMetadata();
      return response.data;
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  const deleteNote = async (id) => {
    try {
      await notesAPI.deleteNote(id);
      setNotes(prev => prev.filter(note => note._id !== id));
      await fetchMetadata();
    } catch (err) {
      setError(err.message);
      throw err;
    }
  };

  useEffect(() => {
    fetchNotes();
    fetchMetadata();
  }, [fetchNotes, fetchMetadata]);

  return {
    notes,
    categories,
    tags,
    loading,
    error,
    fetchNotes,
    createNote,
    updateNote,
    deleteNote,
  };
};
```

### 4. src/components/SearchBar.js

```javascript
import React, { useState, useEffect } from 'react';
import { Search, X } from 'lucide-react';

const SearchBar = ({ onSearch, placeholder = "Search notes..." }) => {
  const [searchTerm, setSearchTerm] = useState('');

  useEffect(() => {
    const delayedSearch = setTimeout(() => {
      onSearch(searchTerm);
    }, 300);

    return () => clearTimeout(delayedSearch);
  }, [searchTerm, onSearch]);

  const clearSearch = () => {
    setSearchTerm('');
    onSearch('');
  };

  return (
    <div className="search-bar">
      <div className="search-input-container">
        <Search className="search-icon" size={20} />
        <input
          type="text"
          placeholder={placeholder}
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          className="search-input"
        />
        {searchTerm && (
          <button onClick={clearSearch} className="clear-search">
            <X size={16} />
          </button>
        )}
      </div>
    </div>
  );
};

export default SearchBar;
```

### 5. src/components/Sidebar.js

```javascript
import React from 'react';
import { Plus, Archive, Pin, Folder, Tag } from 'lucide-react';

const Sidebar = ({ 
  categories, 
  selectedCategory, 
  onCategoryChange, 
  onNewNote,
  showArchived,
  onToggleArchived,
  showPinned,
  onTogglePinned 
}) => {
  return (
    <div className="sidebar">
      <div className="sidebar-header">
        <h2>Notes</h2>
        <button onClick={onNewNote} className="new-note-btn">
          <Plus size={16} />
          New Note
        </button>
      </div>

      <div className="sidebar-section">
        <h3>
          <Folder size={16} />
          Views
        </h3>
        <ul className="sidebar-list">
          <li 
            className={!showArchived && !showPinned ? 'active' : ''}
            onClick={() => {
              onToggleArchived(false);
              onTogglePinned(false);
            }}
          >
            All Notes
          </li>
          <li 
            className={showPinned ? 'active' : ''}
            onClick={() => onTogglePinned(!showPinned)}
          >
            <Pin size={14} />
            Pinned
          </li>
          <li 
            className={showArchived ? 'active' : ''}
            onClick={() => onToggleArchived(!showArchived)}
          >
            <Archive size={14} />
            Archived
          </li>
        </ul>
      </div>

      <div className="sidebar-section">
        <h3>
          <Tag size={16} />
          Categories
        </h3>
        <ul className="sidebar-list">
          <li 
            className={selectedCategory === 'All' ? 'active' : ''}
            onClick={() => onCategoryChange('All')}
          >
            All Categories
          </li>
          {categories.map(category => (
            <li 
              key={category}
              className={selectedCategory === category ? 'active' : ''}
              onClick={() => onCategoryChange(category)}
            >
              {category}
            </li>
          ))}
        </ul>
      </div>
    </div>
  );
};

export default Sidebar;
```

### 6. src/components/NoteCard.js

```javascript
import React from 'react';
import { Pin, Archive, Trash2, Edit } from 'lucide-react';

const NoteCard = ({ note, onEdit, onDelete, onTogglePin, onToggleArchive }) => {
  const formatDate = (date) => {
    return new Date(date).toLocaleDateString('en-US', {
      year: 'numeric',
      month: 'short',
      day: 'numeric',
      hour: '2-digit',
      minute: '2-digit'
    });
  };

  const stripHtml = (html) => {
    const tmp = document.createElement('div');
    tmp.innerHTML = html;
    return tmp.textContent || tmp.innerText || '';
  };

  const getPreview = (content) => {
    const text = stripHtml(content);
    return text.length > 150 ? text.substring(0, 150) + '...' : text;
  };

  return (
    <div className={`note-card ${note.isPinned ? 'pinned' : ''} ${note.isArchived ? 'archived' : ''}`}>
      <div className="note-card-header">
        <h3 className="note-title">{note.title}</h3>
        <div className="note-actions">
          <button 
            onClick={() => onTogglePin(note._id)}
            className={`action-btn ${note.isPinned ? 'active' : ''}`}
            title={note.isPinned ? 'Unpin' : 'Pin'}
          >
            <Pin size={14} />
          </button>
          <button 
            onClick={() => onEdit(note)}
            className="action-btn"
            title="Edit"
          >
            <Edit size={14} />
          </button>
          <button 
            onClick={() => onToggleArchive(note._id)}
            className={`action-btn ${note.isArchived ? 'active' : ''}`}
            title={note.isArchived ? 'Unarchive' : 'Archive'}
          >
            <Archive size={14} />
          </button>
          <button 
            onClick={() => onDelete(note._id)}
            className="action-btn delete"
            title="Delete"
          >
            <Trash2 size={14} />
          </button>
        </div>
      </div>

      <div className="note-content">
        <p>{getPreview(note.content)}</p>
      </div>

      <div className="note-meta">
        <div className="note-category">
          <span className="category-tag">{note.category}</span>
        </div>
        {note.tags && note.tags.length > 0 && (
          <div className="note-tags">
            {note.tags.map((tag, index) => (
              <span key={index} className="tag">{tag}</span>
            ))}
          </div>
        )}
        <div className="note-date">
          {formatDate(note.updatedAt)}
        </div>
      </div>
    </div>
  );
};

export default NoteCard;
```

### 7. src/components/NoteEditor.js

```javascript
import React, { useState, useEffect } from 'react';
import ReactQuill from 'react-quill';
import 'react-quill/dist/quill.snow.css';
import { Save, X, Plus } from 'lucide-react';

const NoteEditor = ({ note, onSave, onCancel, categories }) => {
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');
  const [category, setCategory] = useState('General');
  const [tags, setTags] = useState([]);
  const [newTag, setNewTag] = useState('');
  const [saving, setSaving] = useState(false);

  useEffect(() => {
    if (note) {
      setTitle(note.title || '');
      setContent(note.content || '');
      setCategory(note.category || 'General');
      setTags(note.tags || []);
    }
  }, [note]);

  const handleSave = async () => {
    if (!title.trim()) {
      alert('Please enter a title for your note');
      return;
    }

    setSaving(true);
    try {
      await onSave({
        title: title.trim(),
        content,
        category,
        tags: tags.filter(tag => tag.trim() !== '')
      });
    } catch (error) {
      console.error('Failed to save note:', error);
      alert('Failed to save note. Please try again.');
    } finally {
      setSaving(false);
    }
  };

  const addTag = () => {
    if (newTag.trim() && !tags.includes(newTag.trim())) {
      setTags([...tags, newTag.trim()]);
      setNewTag('');
    }
  };

  const removeTag = (tagToRemove) => {
    setTags(tags.filter(tag => tag !== tagToRemove));
  };

  const modules = {
    toolbar: [
      [{ 'header': [1, 2, 3, false] }],
      ['bold', 'italic', 'underline', 'strike'],
      [{ 'list': 'ordered'}, { 'list': 'bullet' }],
      [{ 'color': [] }, { 'background': [] }],
      ['link', 'code-block'],
      ['clean']
    ],
  };

  return (
    <div className="note-editor">
      <div className="editor-header">
        <h2>{note ? 'Edit Note' : 'New Note'}</h2>
        <div className="editor-actions">
          <button 
            onClick={handleSave} 
            className="save-btn"
            disabled={saving}
          >
            <Save size={16} />
            {saving ? 'Saving...' : 'Save'}
          </button>
          <button onClick={onCancel} className="cancel-btn">
            <X size={16} />
            Cancel
          </button>
        </div>
      </div>

      <div className="editor-form">
        <input
          type="text"
          placeholder="Note title..."
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          className="title-input"
        />

        <div className="form-row">
          <div className="form-group">
            <label>Category</label>
            <select 
              value={category} 
              onChange={(e) => setCategory(e.target.value)}
              className="category-select"
            >
              <option value="General">General</option>
              {categories.map(cat => (
                <option key={cat} value={cat}>{cat}</option>
              ))}
            </select>
          </div>

          <div className="form-group">
            <label>Add Tag</label>
            <div className="tag-input-container">
              <input
                type="text"
                placeholder="Enter tag..."
                value={newTag}
                onChange={(e) => setNewTag(e.target.value)}
                onKeyPress={(e) => e.key === 'Enter' && addTag()}
                className="tag-input"
              />
              <button onClick={addTag} className="add-tag-btn">
                <Plus size={16} />
              </button>
            </div>
          </div>
        </div>

        {tags.length > 0 && (
          <div className="tags-container">
            {tags.map((tag, index) => (
              <span key={index} className="tag-item">
                {tag}
                <button onClick={() => removeTag(tag)} className="remove-tag">
                  ×
                </button>
              </span>
            ))}
          </div>
        )}

        <div className="editor-container">
          <ReactQuill
            theme="snow"
            value={content}
            onChange={setContent}
            modules={modules}
            placeholder="Start writing your note..."
          />
        </div>
      </div>
    </div>
  );
};

export default NoteEditor;
```

### 8. src/components/NoteList.js

```javascript
import React from 'react';
import NoteCard from './NoteCard';

const NoteList = ({ 
  notes, 
  loading, 
  onEdit, 
  onDelete, 
  onTogglePin, 
  onToggleArchive 
}) => {
  if (loading) {
    return (
      <div className="notes-loading">
        <div className="loading-spinner"></div>
        <p>Loading notes...</p>
      </div>
    );
  }

  if (notes.length === 0) {
    return (
      <div className="notes-empty">
        <h3>No notes found</h3>
        <p>Create your first note to get started!</p>
      </div>
    );
  }

  return (
    <div className="notes-grid">
      {notes.map(note => (
        <NoteCard
          key={note._id}
          note={note}
          onEdit={onEdit}
          onDelete={onDelete}
          onTogglePin={onTogglePin}
          onToggleArchive={onToggleArchive}
        />
      ))}
    </div>
  );
};

export default NoteList;
```

### 9. src/App.js

```javascript
import React, { useState, useCallback } from 'react';
import { useNotes } from './hooks/useNotes';
import Sidebar from './components/Sidebar';
import SearchBar from './components/SearchBar';
import NoteList from './components/NoteList';
import NoteEditor from './components/NoteEditor';
import './App.css';

function App() {
  const {
    notes,
    categories,
    loading,
    error,
    fetchNotes,
    createNote,
    updateNote,
    deleteNote,
  } = useNotes();

  const [selectedCategory, setSelectedCategory] = useState('All');
  const [searchTerm, setSearchTerm] = useState('');
  const [showEditor, setShowEditor] = useState(false);
  const [editingNote, setEditingNote] = useState(null);
  const [showArchived, setShowArchived] = useState(false);
  const [showPinned, setShowPinned] = useState(false);

  const handleSearch = useCallback((term) => {
    setSearchTerm(term);
    const filters = {
      search: term,
      category: selectedCategory === 'All' ? undefined : selectedCategory,
      archived: showArchived,
      pinned: showPinned
    };
    fetchNotes(filters);
  }, [selectedCategory, showArchived, showPinned, fetchNotes]);

  const handleCategoryChange = useCallback((category) => {
    setSelectedCategory(category);
    const filters = {
      search: searchTerm,
      category: category === 'All' ? undefined : category,
      archived: showArchived,
      pinned: showPinned
    };
    fetchNotes(filters);
  }, [searchTerm, showArchived, showPinned, fetchNotes]);

  const handleToggleArchived = useCallback((archived) => {
    setShowArchived(archived);
    setShowPinned(false);
    const filters = {
      search: searchTerm,
      category: selectedCategory === 'All' ? undefined : selectedCategory,
      archived: archived,
      pinned: false
    };
    fetchNotes(filters);
  }, [searchTerm, selectedCategory, fetchNotes]);

  const handleTogglePinned = useCallback((pinned) => {
    setShowPinned(pinned);
    setShowArchived(false);
    const filters = {
      search: searchTerm,
      category: selectedCategory === 'All' ? undefined : selectedCategory,
      archived: false,
      pinned: pinned
    };
    fetchNotes(filters);
  }, [searchTerm, selectedCategory, fetchNotes]);

  const handleNewNote = () => {
    setEditingNote(null);
    setShowEditor(true);
  };

  const handleEditNote = (note) => {
    setEditingNote(note);
    setShowEditor(true);
  };

  const handleSaveNote = async (noteData) => {
    try {
      if (editingNote) {
        await updateNote(editingNote._id, noteData);
      } else {
        await createNote(noteData);
      }
      setShowEditor(false);
      setEditingNote(null);
      
      // Refresh the current view
      const filters = {
        search: searchTerm,
        category: selectedCategory === 'All' ? undefined : selectedCategory,
        archived: showArchived,
        pinned: showPinned
      };
      fetchNotes(filters);
    } catch (error) {
      console.error('Failed to save note:', error);
    }
  };

  const handleDeleteNote = async (noteId) => {
    if (window.confirm('Are you sure you want to delete this note?')) {
      try {
        await deleteNote(noteId);
        
        // Refresh the current view
        const filters = {
          search: searchTerm,
          category: selectedCategory === 'All' ? undefined : selectedCategory,
          archived: showArchived,
          pinned: showPinned
        };
        fetchNotes(filters);
      } catch (error) {
        console.error('Failed to delete note:', error);
      }
    }
  };

  const handleTogglePin = async (noteId) => {
    const note = notes.find(n => n._id === noteId);
    if (note) {
      try {
        await updateNote(noteId, { isPinned: !note.isPinned });
        
        // Refresh the current view
        const filters = {
          search: searchTerm,
          category: selectedCategory === 'All' ? undefined : selectedCategory,
          archived: showArchived,
          pinned: showPinned
        };
        fetchNotes(filters);
      } 

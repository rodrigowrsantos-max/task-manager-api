# Task Manager API (Node.js + TypeScript)

API RESTful para gerenciamento de tarefas desenvolvida em **Node.js** utilizando **TypeScript** e **Express**.

## 🚀 Tecnologias Utilizadas

- Node.js
- TypeScript
- Express
- ts-node-dev

## 📌 Estrutura e Rotas

- `GET /tasks` - Listar todas as tarefas
- `GET /tasks/:id` - Buscar tarefa por ID
- `POST /tasks` - Criar nova tarefa
- `PUT /tasks/:id` - Atualizar tarefa
- `DELETE /tasks/:id` - Remover tarefa

## 💻 Exemplo de Código (TypeScript)

```typescript
import express, { Request, Response } from 'express';

const app = express();
app.use(express.json());

interface Task {
  id: number;
  title: string;
  completed: boolean;
}

let tasks: Task[] = [
  { id: 1, title: 'Estudar TypeScript', completed: true },
  { id: 2, title: 'Desenvolver API Node.js', completed: false }
];

app.get('/tasks', (req: Request, res: Response) => {
  res.json({ success: true, data: tasks });
});

app.post('/tasks', (req: Request, res: Response) => {
  const { title } = req.body;
  const newTask: Task = { id: tasks.length + 1, title, completed: false };
  tasks.push(newTask);
  res.status(201).json({ success: true, data: newTask });
});

app.listen(3000, () => console.log('Server running on port 3000'));


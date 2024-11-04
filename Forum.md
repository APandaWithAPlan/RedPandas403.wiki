# Forum

### Files
- `/components/Forum.js`
- `/components/QuestionPage.js`

### Description
The forum allows users to post questions, view others' posts, and participate in discussions, fostering community interaction. It serves as a platform for users to seek advice, share knowledge, and engage with other members.

### Accessed Components
- `QuestionPage.js` is accessible from `Forum.js`.

---

### Forum Overview
The forum provides an interactive space for users to:
- **Ask questions** and seek help on various topics.
- **View answers** and discussions posted by other users.
- **Reply to questions** or upvote responses to highlight helpful answers.

---

### Key Components

- **Forum.js**  
  - Displays a list of all questions posted by users.
  - Users can click on a question to view its details, which navigates to `QuestionPage.js`.
  - Fetches questions from the database and dynamically updates the display to show recent posts.

- **QuestionPage.js**  
  - Displays a single question along with all associated answers.
  - Allows users to reply to the question and upvote or downvote answers.
  - Includes a reporting feature, where users can report inappropriate content (questions or answers).
  - Retrieves the question and its answers from the database using Supabase based on the question’s ID, enabling users to participate in a focused discussion.

  ```javascript
  // Example of fetching a question and its answers in QuestionPage.js
  useEffect(() => {
      const fetchQuestionAndAnswers = async () => {
          const { data: questionData } = await supabase
              .from('questions')
              .select('*')
              .eq('id', id)
              .single();

          setQuestion(questionData);

          const { data: answersData } = await supabase
              .from('answers')
              .select('id, answer, created_at, user_id, users (username), like_ratio, like_count')
              .eq('question_id', id)
              .order('created_at', { ascending: true });

          setAnswers(answersData);
      };

      fetchQuestionAndAnswers();
  }, [id]);

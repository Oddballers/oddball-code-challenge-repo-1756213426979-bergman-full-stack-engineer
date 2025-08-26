# oddball-code-challenge-repo-1756213426979-bergman-full-stack-engineer

# Coding Challenge

## Problem Description
Welcome, Josh! As a Full Stack Engineer, you'll be tasked with developing a simple form submission application. This application will allow users to dynamically generate forms based on a JSON schema and submit their data via a RESTful API. Your goal is to implement a React front-end that utilizes the VA Design System while ensuring the application meets accessibility standards. You will also need to create a back-end using Ruby on Rails that validates and stores the submitted data.

## Requirements
1. **Front-End**: Create a React application that:
   - Generates a form based on a provided JSON schema.
   - Includes validation for form fields.
   - Submits the form data to a back-end API.
   - Follows the VA Design System for UI components.
   - Ensures accessibility for users (WCAG compliance).

2. **Back-End**: Create a Ruby on Rails API that:
   - Accepts form submissions.
   - Validates incoming data against the JSON schema.
   - Returns appropriate success or error messages.
   - Stores valid submissions in a database.

## Technical Specifications
- Use **React** (with hooks) for the front-end.
- Use **Ruby on Rails** for the back-end.
- Follow RESTful API design principles.
- Utilize a JSON schema library for validation (e.g., `ajv` for React).
- Ensure the application is compliant with Section 508 accessibility standards.
- Use Git for version control and maintain a clear commit history.

## Evaluation Criteria
- Code quality and organization (is the code readable and maintainable?).
- Functionality (does the application work as intended?).
- Accessibility compliance (is the application accessible to users with disabilities?).
- Use of best practices in both front-end and back-end development.
- Completion within the 90-minute timeframe.

## Submission Instructions
1. Fork this repository and create a new branch for your work.
2. Implement the front-end and back-end according to the specifications above.
3. Create a README.md file that explains how to run your application, including any setup steps.
4. Push your branch to your forked repository and submit a pull request for review.

## Starter Code Files
Below are some starter code files to help you get started. Note that there are intentional bugs in the code; identifying and fixing these bugs will be part of the challenge.

### 1. Front-End: `App.js`
```javascript
import React, { useState } from 'react';
import axios from 'axios';

const App = () => {
    const [formData, setFormData] = useState({});

    const handleChange = (e) => {
        setFormData({
            ...formData,
            [e.target.name]: e.target.value
        });
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        try {
            const response = await axios.post('http://localhost:3000/api/forms', formData);
            alert("Form submitted successfully!");
        } catch (error) {
            alert("Failed to submit the form: " + error.message);
        }
    };

    return (
        <form onSubmit={handleSubmit}>
            <input type="text" name="name" onChange={handleChange} placeholder="Name" />
            <input type="email" name="email" onChange={handleChange} placeholder="Email" />
            <button type="submit">Submit</button>
        </form>
    );
};

export default App;
```

### 2. Back-End: `forms_controller.rb`
```ruby
class FormsController < ApplicationController
    def create
        form_data = params.require(:form).permit(:name, :email)
        
        # Validate data against JSON schema (this is just a placeholder)
        unless valid_schema?(form_data)
            render json: { errors: "Invalid data" }, status: :unprocessable_entity
            return
        end

        # Save to database (assuming a Form model exists)
        form = Form.new(form_data)
        if form.save
            render json: { message: 'Form submitted successfully' }, status: :created
        else
            render json: { errors: form.errors.full_messages }, status: :unprocessable_entity
        end
    end

    private

    def valid_schema?(data)
        # Placeholder for actual schema validation logic
        true
    end
end
```

### 3. Model: `form.rb`
```ruby
class Form < ApplicationRecord
    validates :name, presence: true
    validates :email, presence: true, format: { with: URI::MailTo::EMAIL_REGEXP }
end
```

### 4. Migration: `create_forms.rb`
```ruby
class CreateForms < ActiveRecord::Migration[6.0]
    def change
        create_table :forms do |t|
            t.string :name
            t.string :email

            t.timestamps
        end
    end
end
```

### Notes:
- Remember to run the necessary migrations and start the Rails server before testing the front-end application.
- The application should be able to handle form submissions based on the defined schema, but errors may be present in the starter code. Good luck identifying and fixing those!

Feel free to reach out if you have any questions during your implementation. Happy coding!
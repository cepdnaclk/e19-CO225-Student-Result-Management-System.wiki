## loginActivity

The `loginActivity` class handles the login functionality and redirects users to different home pages based on their role within the application.

### Purpose

The purpose of this class is to authenticate users and navigate them to the appropriate home page based on their role.

### Usage

To use the `loginActivity` class, follow these steps:

1. Declare the necessary UI components:
   - `editTextUsername`: EditText field for the username input.
   - `editTextPassword`: EditText field for the password input.
   - `loginBtn`: Button to trigger the login process.
   - `tvRedirect`: TextView to navigate to the signup activity.

2. Initialize the FirebaseAuth object:
   - `userAuth`: Instance of FirebaseAuth for user authentication.

3. Implement the login functionality:
   - Retrieve the entered username and password when the `loginBtn` is clicked.
   - Validate the inputs and display error messages if necessary.
   - Authenticate the user using the `signInWithEmailAndPassword` method from `userAuth`.
   - Based on the username prefix, redirect the user to the respective home page activity:
     - If the username starts with "e", redirect to `StudentHomeActivity`.
     - If the username starts with "cc", redirect to `CoordinatorHomeActivity`.
     - If the username starts with "a", redirect to `AdministratorHomeActivity`.
     - Otherwise, display an invalid username message.

4. Implement the signup navigation:
   - When the `tvRedirect` is clicked, navigate to the signup activity using an intent.


```java
package com.example.student_result_management_system;

import android.content.Intent;
import android.os.Bundle;
import android.text.TextUtils;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;

import com.google.android.gms.tasks.OnCompleteListener;
import com.google.android.gms.tasks.Task;
import com.google.firebase.auth.AuthResult;
import com.google.firebase.auth.FirebaseAuth;

public class loginActivity extends AppCompatActivity {
    private EditText editTextUsername, editTextPassword;
    private Button loginBtn;
    private TextView tvRedirect;
    private FirebaseAuth userAuth;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_login);

        editTextUsername = findViewById(R.id.username);
        editTextPassword = findViewById(R.id.password);
        loginBtn = findViewById(R.id.Login);
        tvRedirect = findViewById(R.id.signUp_link);

        userAuth = FirebaseAuth.getInstance();

        loginBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String username = editTextUsername.getText().toString();
                String password = editTextPassword.getText().toString();
                String email = username + "@eng.pdn.ac.lk";

                if (TextUtils.isEmpty(username)){
                    Toast.makeText(loginActivity.this, "Enter the username", Toast.LENGTH_LONG).show();
                    return;
                }
                if (TextUtils.isEmpty(password)){
                    Toast.makeText(loginActivity.this, "Enter the Password", Toast.LENGTH_LONG).show();
                    return;
                }

                if (username.startsWith("e")) {
                    userAuth.signInWithEmailAndPassword(email, password)
                            .addOnCompleteListener(loginActivity.this, new OnCompleteListener<AuthResult>() {
                                @Override
                                public void onComplete(@NonNull Task<AuthResult> task) {
                                    if (task.isSuccessful()) {
                                        Toast.makeText(loginActivity.this, "Success!", Toast.LENGTH_SHORT).show();
                                        Intent intent = new Intent(loginActivity.this, StudentHomeActivity.class);
                                        intent.putExtra("StudentID", username);
                                        startActivity(intent);
                                        finish();
                                    } else {
                                        Toast.makeText(loginActivity.this, "Invalid username or password.", Toast.LENGTH_SHORT).show();
                                    }
                                }
                            });

                } else if (username.startsWith("cc")) {
                    startActivity(new Intent(loginActivity.this, CoordinatorHomeActivity.class));
                    finish();
                } else if (username.startsWith("a")) {
                    startActivity(new Intent(loginActivity.this, AdministratorHomeActivity.class));
                    finish();
                } else {
                    Toast.makeText(loginActivity.this, "Invalid username", Toast.LENGTH_LONG).show();
                }
            }
        });

        tvRedirect.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Intent intent = new Intent(loginActivity.this, SignupActivity.class);
                startActivity(intent);
            }
        });
    }
}

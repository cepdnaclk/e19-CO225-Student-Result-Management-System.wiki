<p align="center">
  <img src="https://github.com/MohamedFahman/StudentResultSystem/blob/main/SignUp.jpg" width="250" height="500" /></p><br>

The `SignupActivity` class handles the user registration functionality.

### Purpose

The purpose of this class is to allow users to create an account by providing a username, password, and confirmation password. The class verifies the user's inputs, checks if the username is available, and creates a new user in the Firebase Authentication system.


### The signup functionality:
   - Retrieve the entered username, password, and confirmation password when the `SignupBtn` is clicked.
   - Validate the inputs and display error messages if necessary.
   - Check if the email (username + "@eng.pdn.ac.lk") already exists in the database using a query on the `Student` child node.
   - If the email exists, create the user in Firebase Authentication using `createUserWithEmailAndPassword`.
   - Update the password field in the corresponding database reference using `childRef.child("password").setValue(pswd)`.
   - Display appropriate success or failure messages based on the operations performed.


```java
package com.example.student_result_management_system;

import android.content.Intent;
import android.os.Bundle;
import android.text.TextUtils;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.ImageButton;
import android.widget.Toast;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;

import com.google.android.gms.tasks.OnFailureListener;
import com.google.android.gms.tasks.OnSuccessListener;
import com.google.firebase.auth.FirebaseAuth;
import com.google.firebase.auth.FirebaseUser;
import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.Query;
import com.google.firebase.database.ValueEventListener;

public class SignupActivity extends AppCompatActivity {
    private EditText userName;
    private EditText password;
    private EditText confirmPass;
    private ImageButton backNavigator;
    private Button SignupBtn;
    private DatabaseReference reff;

    @Override
    protected void onCreate(Bundle savedInstanceState){
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_signup);

        userName = findViewById(R.id.username);
        password = findViewById(R.id.password);
        confirmPass = findViewById(R.id.ConfirmPassword);
        backNavigator = findViewById(R.id.backnav);
        SignupBtn = findViewById(R.id.Signup);

        backNavigator.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                onBackPressed();
                finish();
            }
        });

        SignupBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String uName = userName.getText().toString();
                String pswd = password.getText().toString();
                String cPswd = confirmPass.getText().toString();
                String email = uName + "@eng.pdn.ac.lk";

                if (TextUtils.isEmpty(uName)){
                    Toast.makeText(SignupActivity.this, "Enter the username", Toast.LENGTH_SHORT).show();
                    return;
                }
                if (TextUtils.isEmpty(pswd)){
                    Toast.makeText(SignupActivity.this, "Enter the Password", Toast.LENGTH_SHORT).show();
                    return;
                }
                if (TextUtils.isEmpty(cPswd)){
                    Toast.makeText(SignupActivity.this, "Enter the Confirmation password", Toast.LENGTH_SHORT).show();
                    return;
                }

                if (!pswd.equals(cPswd)) {
                    Toast.makeText(SignupActivity.this, "Confirmation Password is different", Toast.LENGTH_SHORT).show();
                    return;
                }

                reff = FirebaseDatabase.getInstance().getReference().child("Student");
                Query query = reff.orderByChild("Email(eng)").equalTo(email);
                query.addListenerForSingleValueEvent(new ValueEventListener() {
                    @Override
                    public void onDataChange(@NonNull DataSnapshot snapshot) {
                        if (snapshot.exists()) {
                            FirebaseAuth.getInstance().createUserWithEmailAndPassword(email, pswd)
                                    .addOnCompleteListener(task -> {
                                        if (task.isSuccessful()){
                                            FirebaseUser user = task.getResult().getUser();
                                            String userId = user.getUid();

                                            for (DataSnapshot childSnapshot : snapshot.getChildren()) {
                                                DatabaseReference childRef = childSnapshot.getRef();

                                                childRef.child("password").setValue(pswd)
                                                        .addOnSuccessListener(new OnSuccessListener<Void>() {
                                                            @Override
                                                            public void onSuccess(Void aVoid) {
                                                                Toast.makeText(SignupActivity.this, "Sign-up successful!", Toast.LENGTH_SHORT).show();
                                                            }
                                                        })
                                                        .addOnFailureListener(new OnFailureListener() {
                                                            @Override
                                                            public void onFailure(@NonNull Exception e) {
                                                                Toast.makeText(SignupActivity.this, "Sign-up failed.", Toast.LENGTH_SHORT).show();
                                                            }
                                                        });
                                            }
                                        }
                                        else {
                                            Toast.makeText(SignupActivity.this, "Sign-up failed!", Toast.LENGTH_SHORT).show();
                                        }
                                    });
                        } else {
                            Toast.makeText(SignupActivity.this, "Invalid username", Toast.LENGTH_SHORT).show();
                        }
                    }

                    @Override
                    public void onCancelled(@NonNull DatabaseError error) {
                        // Handle the error
                    }
                });
            }
        });
    }
}

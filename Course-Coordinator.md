<p align="center">
  <img src="https://github.com/sanhaz25/Test01/blob/main/Screenshot%202023-07-02%20234320.png" width="300" height="600" /></p><br>

## Features and Functionalities

The course coordinator's side mainly consists of three categories. "Inquiries" displays all the inquiries received by students and administrators. "Results" showcases the selected results, and it allows the course coordinator to upload the corresponding result files through the link provided by the admin. The "Profile" section provides details about the course coordinator and enables them to edit this information.<br>

- **Uploading Results**<br>
When the administrator sends a request to upload the final grades for a course, Course Coordinators can easily fulfill this task through the application without requiring login or sign-up. They navigate to the relevant course and input the grades or marks achieved by students, ensuring the accuracy and integrity of the grading process. These uploaded results serve as the official records, providing students with a reliable and standardized assessment of their academic performance.

- <b>Inquiry Checking</b><br>
Course Coordinators, as knowledgeable facilitators, have access to a system feature that allows them to view and respond to messages or inquiries sent by students. This functionality enables them to provide timely and personalized support, addressing any concerns related to course content, assessment criteria, or grading procedures. By actively engaging with student inquiries, Course Coordinators establish a nurturing learning environment, promoting effective communication and fostering a sense of collaboration and academic growth.

- **Course Coordinator's Profile**<br>
Course Coordinators within ACHIEVO have an individual profile that showcases essential information such as their name, department, qualifications, and a profile picture. This comprehensive profile page serves as a professional representation of the Course Coordinator and can be accessed by other users who log into the system. Course Coordinators have the flexibility to update and edit their profile details at any time, ensuring the accuracy and relevance of their professional information. This feature promotes transparency, collaboration, and effective communication among users within the system, fostering a sense of trust and credibility in the academic community.

### Additional Features 
- **Result Activity**

```java
package com.example.myapplication;

import androidx.appcompat.app.AppCompatActivity;

import android.os.Bundle;
import android.view.View;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.Spinner;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.Spinner;
import android.widget.Toast;

public class ResultsActivity extends AppCompatActivity implements AdapterView.OnItemSelectedListener {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_results);
        getSupportActionBar().setDisplayHomeAsUpEnabled(true);

        // Batch Spinner
        Spinner batchSpinner = findViewById(R.id.batchSpinner);
        batchSpinner.setOnItemSelectedListener(this);

        ArrayAdapter<CharSequence> batchAdapter = ArrayAdapter.createFromResource(
                this,
                R.array.batch_array,
                android.R.layout.simple_spinner_item
        );
        batchAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        batchSpinner.setAdapter(batchAdapter);

        // Course Spinner
        Spinner courseSpinner = findViewById(R.id.courseSpinner);
        courseSpinner.setOnItemSelectedListener(this);

        ArrayAdapter<CharSequence> courseAdapter = ArrayAdapter.createFromResource(
                this,
                R.array.course_array,
                android.R.layout.simple_spinner_item
        );
        courseAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        courseSpinner.setAdapter(courseAdapter);

        // Semester Spinner
        Spinner semesterSpinner = findViewById(R.id.semesterSpinner);
        semesterSpinner.setOnItemSelectedListener(this);

        ArrayAdapter<CharSequence> semesterAdapter = ArrayAdapter.createFromResource(
                this,
                R.array.semester_array,
                android.R.layout.simple_spinner_item
        );
        semesterAdapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        semesterSpinner.setAdapter(semesterAdapter);

        // Upload Results CardView
        View uploadResultsCardView = findViewById(R.id.upload);
        uploadResultsCardView.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                openFileUploadActivity();
            }
        });


    }



    @Override
    public void onItemSelected(AdapterView<?> parent, View view, int position, long id) {
        int spinnerId = parent.getId();
        String selectedItem = parent.getItemAtPosition(position).toString();
        String message = "";

        if (spinnerId == R.id.batchSpinner) {
            message = "Selected Batch: " + selectedItem;
        } else if (spinnerId == R.id.courseSpinner) {
            message = "Selected Course: " + selectedItem;
        } else if (spinnerId == R.id.semesterSpinner) {
            message = "Selected Semester: " + selectedItem;
        }

        Toast.makeText(this, message, Toast.LENGTH_SHORT).show();
    }

    @Override
    public void onNothingSelected(AdapterView<?> parent) {
        // Do nothing
    }

    private void openFileUploadActivity() {
        Intent intent = new Intent(this, FileUploadActivity.class);
        startActivity(intent);
    }
}

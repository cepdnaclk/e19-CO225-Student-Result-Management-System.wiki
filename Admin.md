<p align="center">
  <img src="https://github.com/sanhaz25/Test01/blob/main/Screenshot%202023-07-02%20234831.png" width="300" height="600" /></p><br>

## Features and Functionalities 
The admin side primarily consists of four categories. There is the "Admin's Profile" section, which provides information about the admin. There are the "Inquiries" received by the course coordinator, which are accessible to the admin. Additionally, the "Results" category allows the admin to obtain results for the courses which are already in. In the "Course Registration" the admin has the capability to register and save new courses as well. Furthermore, the admin can request results, save them, and send them to the course coordinator. This message will be sent to the course coordinator's inquiries section. Subsequently, the course coordinator can upload the results and respond to the admin.<br>

- **Course Registration**<br>
The Admin role within ACHIEVO holds the crucial responsibility of registering courses within the system, ensuring a comprehensive and organized representation of the academic curriculum. With meticulous attention to detail, the Admin enters essential course information, including course code, name, credits, and coordinator details. This information enables the accurate categorization and management of courses within the student result management system. Moreover, the Admin possesses the authority to register courses for each batch or delegate this task to Student Field Administrators, who specialize in managing courses for specific fields within the batch. This flexible approach caters to the diverse academic requirements of different disciplines and ensures a seamless course registration process.<br>

- **Requesting Results**<br>
The Admin plays a pivotal role in the result management process by facilitating the seamless upload of final grades for specific courses through a streamlined request system. Leveraging this functionality, the Admin can request Course Coordinators to upload the final grades by providing a relevant link within the application. Notably, Course Coordinators are not required to go through the hassle of login or sign-up procedures to complete this task. This efficient process ensures that Course Coordinators can promptly upload the grades, allowing for accurate and timely result management within ACHIEVO. By exercising their authority in requesting results, the Admin establishes an effective and centralized workflow that fosters transparency and reliability in the student result management system.<br>

- **Admin's Profile Page**<br>
The Admin's Profile page in ACHIEVO serves as a dedicated space for the system administrator to manage their personal information and maintain an up-to-date profile. It provides essential details, including the administrator's full name, batch or academic year, and registration number. Additionally, the profile page allows the admin to upload and display a profile picture, enabling a personalized touch.<br>

- **Inquiries**<br>
ACHIEVO offers a robust inquiry functionality that enables the system administrator (admin) to initiate communication with course coordinators regarding the uploading of results. Through the dedicated inquiry feature, the admin can send specific messages and inquiries to the respective course coordinators, ensuring streamlined and transparent communication. These inquiries from the admin will appear within the Inquiry page of the course coordinator's user interface.
Expanding the chat system would enable students to directly connect with their instructors and engage in academic discussions or seek assistance related to their results. Similarly, instructors can utilize the chat functionality to respond to student inquiries, provide guidance, and offer support.

### Additional Features
- **Admin Inquiry Adapter**

```java
package com.example.myapplication;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import androidx.recyclerview.widget.RecyclerView;

import android.content.Context;
import android.content.Intent;
import android.os.Bundle;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;

import java.util.List;

public class AdminInquiryAdapter extends RecyclerView.Adapter<InquiryViewHolder> {

    Context context;
    List<Inquiry> inquiryList;

    public AdminInquiryAdapter(Context context, List<Inquiry> inquiryList) {
        this.context = context;
        this.inquiryList = inquiryList;
    }


    @NonNull
    @Override
    public InquiryViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(context).inflate(R.layout.inquiry_view, parent, false);
        InquiryViewHolder viewHolder = new InquiryViewHolder(view);

        // Set the click listener for the card view
        view.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                int position = viewHolder.getBindingAdapterPosition();
                if (position != RecyclerView.NO_POSITION) {
                    Inquiry inquiry = inquiryList.get(position);

                    // Create an intent to open the InquiryDetailsActivity
                    Intent intent = new Intent(context, AdminInquiryDetailActivity.class);
                    intent.putExtra("sender", inquiry.getSender());
                    intent.putExtra("title", inquiry.getTitle());
                    intent.putExtra("body", inquiry.getBody());
                    intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK); // Add this line

                    // Start the activity
                    context.startActivity(intent);
                }
            }
        });

        return viewHolder;
    }


    @Override
    public void onBindViewHolder(@NonNull InquiryViewHolder holder, int position) {
        holder.sender.setText(inquiryList.get(position).getSender());
        holder.title.setText(inquiryList.get(position).getTitle());
        holder.body.setText(inquiryList.get(position).getBody());

    }

    @Override
    public int getItemCount() {
        return inquiryList.size();
    }

    public void adminSetInquiryList(List<Inquiry> inquiryList) {
        this.inquiryList = inquiryList;
        notifyDataSetChanged();
    }
}
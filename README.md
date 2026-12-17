# path

https://app.notion.com/p/FS-TASK-436e5b326760801ab151fcdfaab9152c?source=copy_link

# path and fs

https://app.notion.com/p/file-sytem-437e5b3267608038b868c1ee0c238651?source=copy_link


const fs = require("fs");
const path = require("path");

// PATH SETUP
const dataDir = path.join(__dirname, "data");
const reportDir = path.join(__dirname, "reports");

const studentFile = path.join(dataDir, "students.txt");
const activityFile = path.join(dataDir, "activity.txt");
const reportFile = path.join(reportDir, "report.txt");

// CREATE FOLDERS
fs.mkdirSync(dataDir, { recursive: true });
fs.mkdirSync(reportDir, { recursive: true });

// CREATE FILES IF NOT EXIST
if (!fs.existsSync(studentFile)) {
    fs.writeFileSync(studentFile,
        "101 | Harsh | Node.js | 85\n" +
        "102 | Rahul | React | 72\n" +
        "103 | Priya | JavaScript | 91\n" +
        "104 | Aman | Node.js | 78\n" +
        "105 | Neha | React | 65\n" +
        "106 | Rohan | JavaScript | 35\n" +
        "107 | Simran | Node.js | 88\n" +
        "108 | Karan | React | 45"
    );
}



middleware notes 
https://app.notion.com/p/middleware-3b1e5b326760801192bcf1650412bdc5?source=copy_link

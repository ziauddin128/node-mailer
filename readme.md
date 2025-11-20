```
const nodemailer = require("nodemailer");
const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: "from@gmail.com", // From Email
    pass: "password", // App Password
  },
});


const info = await transporter.sendMail({
  from: '"Message From Bistro Boss" <maddison53@ethereal.email>', // From Email
  to: "ziabackbencherstudio2000@gmail.com", // to Email
  subject: "Order Confirmed",
  text: "Hello world?",
  html: `This is the message from email`,
});

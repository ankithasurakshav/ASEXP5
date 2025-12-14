5
^app.js 

const express = require("express"); 
const dotenv = require("dotenv").config(); 
const connectDB = require('./config/dbConnect'); 
connectDB(); 
 
const app = express(); 
 
const PORT = 5000; 
app.use(express.json()); 
 
const contactRoutes = require('./routes/contactRoutes'); 
 
app.use("/api/contacts",contactRoutes); 
 
app.listen(PORT,()=>{ 
    console.log("SERVER IS RUNNING AT PORT 5000"); 
     
});



 
^routes/contactRoutes.js 


const express = require("express"); 
const router = express.Router(); 
const {getContact,createContact,updateContact,deleteContact} = 
require('../controllers/contactController'); 
 
 
router.get('/:id',getContact); 
router.post('/',createContact); 
router.put('/:id',updateContact) 
router.delete('/:id',deleteContact) 
 
module.exports = router;  //export


^config/dbConnect.js 


const mongoose = require('mongoose'); 
const dotenv = require('dotenv').config(); 
 
const connectDB = async()=>{ 
    try{ 
        const connect = await mongoose.connect(process.env.CONNECTION_STRING); 
        console.log("database connected"); 
    
    } 
    catch(err){ 
        console.log(err); 
         
    } 
} 
 
module.exports = connectDB;



^model/contactModel.js


const mongoose = require('mongoose'); 
 
const contactSchema = mongoose.Schema({ 
    name:{ 
        type:String, 
        required:[true,"Please add the contact name"] 
    }, 
    email:{ 
        type:String, 
        required:[true,"Please add the contact email"] 
    }, 
    phone:{ 
        type:String, 
        required:[true,"Please add the contact number"] 
 
    } 
}); 
 
module.exports = mongoose.model("Contact",contactSchema);



^controllers/contactController.js 


const Contact = require("../model/contactModel"); 
 
const getContact = async (req, res) => { 
 
    try { 
        const contact = await Contact.findById(req.params.id); 
        if(!contact){ 
            res.status(400).json({ message: "contact not found" }); 
  } 
        res.status(200).json(contact); 
        } 
    catch (error) { 
        console.log(error) 

    } 
} 
const createContact = async (req, res) => { 
    try { 
        const { name, email, phone } = req.body; 
        if (!name || !email || !phone) { 
            res.status(400).json({ message: "All fields are required" }); 
        } 
        const contact = await Contact.create({ 
            name, 
            email, 
            phone 
        }); 
        res.status(201).json({ message: "A new contact is created" }); 
 
       } 
    catch (error) { 
        console.log(error) 
 
    } 
} 
const updateContact = async (req, res) => { 
    try { 
        const contact = await Contact.findById(req.params.id); 
        if(!contact){ 
        res.status(400).json({ message: "contact not found" }); 
  } 
        // Use findByIdAndUpdate to update the document 
        const updatedContact = await Contact.findByIdAndUpdate( 
            req.params.id, // ID of the document to update 
            req.body,      // Data to update with (sent from the client) 
            { new: true }  // Option: returns the newly updated document 
        ); 
 
        // Return the updated contact object 
        res.status(200).json(updatedContact); 
 
    } 
    catch (error) { 
        console.log(error) 
        res.status(500).json({ message: "Server error during update" }); 
    } 
} 
const deleteContact = async (req, res) => { 
    try { 
        const contact = await Contact.findById(req.params.id); 
        if(!contact){ 
            res.status(404).json({ message: "Contact not found" }); 

            return; 
        } 
 
        // Use findByIdAndDelete (or contact.deleteOne()) to remove the document 
        await Contact.findByIdAndDelete(req.params.id); 
 
        res.status(200).json(contact); // Respond with the deleted object or a success message 
 
    } 
    catch (error) { 
        console.log(error) 
        res.status(500).json({ message: "Server error during deletion" }); 
    } 
} 
module.exports = { 
 
    getContact, 
    createContact, 
    updateContact, 
    deleteContact 
}



^.env 



CONNECTION_STRING = "mongodb+srv://ankithasuraksha417_db_user:EGppMVflI6T2nDHm@cluster0.smm7ff9.mongodb.net/?appName=Cluster0"

COPY PASTE FROM MONGODB CONNECT-> DRIVES=> COPY LINK AND COPY PASSWORD AND UPGRADE USER AND SAVE

^.gitignore


.env 
/node_modules 


TO RUN IN TERMINAL

npm init
              enter enter package.json created
npm i express

npm i nodemon

    in package.json add ,     "start":"nodemon app.js"

npm start

clt+c  

npm i dotenv


npm i mongoose

npm i mongodb

npm start


in thunderclient   POST  http://localhost:5000/api/contacts
under body 
{
  "name":"ank",
  "email":"ank@gmail.com",
  "phone":"456"
}


in mongobd atlas open browse connection
COPY PASTE THE ID 

GET:http://localhost:5000/api/contacts/693eb5f9a5ccd0796193a568

DELETE:http://localhost:5000/api/contacts/693eb5f9a5ccd0796193a568




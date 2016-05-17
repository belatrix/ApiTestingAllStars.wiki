### **Category List Test**

**Description:** Provides the list of all the categories   
**Endpoint:** /api/category/list/   
**Request:** GET   
**Params:**
* pk - {Number}
* name - {String}
* weight - {Number}
* comment_required - {Boolean}

### **Subcategory List according the ID**

**Description:** Provides the subcategory list according the ID is entered, for testing purpose all the IDs obtained from the previous test are used on this testing    
**Endpoint:** /api/category/{category_id}/subcategory/list/     
**Request:** GET     
**Params:**
* pk - {Name}
* name - {String}

### **Keyword List**

**Description:** Provides the list of keywords ordered by name      
**Endpoint:** /api/category/keyword/list/     
**Request:** GET    
**Params:**     
* pk - {Number}
* name - {String}

### **Subcategory List**

**Description:** Provides the list of all the subcategories ordered by name    
**Endpoint:** /api/category/subcategory/list/      
**Request:** GET     
**Params:**
* pk - {Number}
* name - {String}

### **Subcategory to Category**

**Description:** Provides the list of all the categories where the entered subcategory can be used, for testing purposes all the categories id obtained from the previous testing will be use for this test      
**Endpoint:** /api/category/subcategory/{subcategory_id}/   
**Request:** GET    
**Params:**
* pk - {Number}
* name - {String}
* category - {   
    id - {Number}     
    name - {String}     
    weight - {Number}     
    comment_required - {Boolean}     
  }
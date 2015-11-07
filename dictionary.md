    `
    int words; 
    //defining node struct

    typedef struct node
    {
    char word[LENGTH+1];
    struct node* next;
    }
    node;

    node* hashtable[676]; 
    //hash function
    unsigned int hashf(const char* s)
    {
        int first = s[0] - 'a';
        int second = s[1] - 'a';
        int index = first*26 + second;
        
        return index;
    }

    /**
     * Returns true if word is in dictionary else false.
     */
    bool check(const char* word)
    {
    node* cursor = hashtable[hashf(word)];
   
    while (cursor != NULL)
    {
    int compare = strcmp(word, cursor->word);
   
    if (compare == 0)
    {
        return true;  
    }
   
   
    cursor=cursor->next;
    }
   
    }
    return false;
    }

    /**
     * Loads dictionary into memory.  Returns true if successful else false.
     */
    bool load(const char* dictionary)
    {
  
  
    FILE* file = fopen(dictionary, "r");
    
    for(int i=0; i<676; i++)
    {
        hashtable[i] = NULL;
    }
     
    char key[LENGTH+1];         
    while (fgets(key,LENGTH,file) == key)
    {
       //mallocquing   
             
       node* new_node = malloc(sizeof(node));
       strcpy(new_node->word, key);
       
       
       //hashing
       int value = hashf(new_node->word);
       
       //inserting
       node* cursor = hashtable[value] ;
       
       while(cursor != NULL)
       {
       
          cursor = cursor->next;
      
       }
       new_node->next = cursor;
       cursor = new_node;
       new_node->next = NULL;
       words ++;
       
    
     } 
    
      printf("%i\n", words);
      return true;
      }
      `

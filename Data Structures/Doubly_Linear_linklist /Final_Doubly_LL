#include<stdio.h>
#include<stdlib.h>
#pragma pack(1)
typedef struct node
{
    int data;
    struct node *next;
    struct node *prev;     
}NODE,*PNODE,**PPNODE;

void InsertFirst(PPNODE first,int iNo)
{
    PNODE newn=NULL;
    newn=(PNODE)malloc(sizeof(NODE));

    newn->data = iNo;
    newn->next=NULL;
    newn->prev=NULL;        

    if(*first==NULL)      
    {
        *first=newn;
    }
    else                     
    {
        newn->next=*first;
         (*first)->prev=newn;
         *first=newn;
    }
}
void InsertLast(PPNODE first,int iNo)
{
    PNODE newn=NULL;
    PNODE temp=NULL;

    newn=(PNODE)malloc(sizeof(NODE));

    newn->data = iNo;
    newn->next=NULL;
    newn->prev=NULL;        

    if(*first==NULL)       
    {
        *first=newn;
    }
    else                     
    {
     temp=*first;
     while(temp->next!=NULL )
        {
            temp=temp->next;
        }
        temp->next=newn;
        newn->prev=temp;        

    }   
}
void DeleteFirst(PPNODE first)
{
    PNODE temp=NULL;
  if(*first==NULL)    
  {
     return ;
  }
  else if ((*first)->next==NULL)       
  {
      free(*first);
      *first=NULL;
  }
  else        
  {
    temp=*first;

    *first=(*first)->next;
    (*first)->prev=NULL;

    free(temp); 
  } 
}
void DeleteLast(PPNODE first)

   {
    PNODE temp=NULL;
  if(*first==NULL)    
  {
    free(*first);
    *first=NULL;
  }
  else if ((*first)->next==NULL)        
  {
      free(*first);
      *first=NULL;
  }
  else        
  {
      temp=*first;

      while(temp->next->next!=NULL)
      {
        temp=temp->next;
      }
      free(temp->next);
      temp->next=NULL;
  } 
}
void Display(PNODE first)
{

    printf("Elements of the linked list are:\n");
    printf("NULL <=>");
        while(first !=NULL)
        {
            printf("|%d|<=>",first->data);
            first=first->next;
        }  
}
int Count(PNODE first)
{   
    int iCount=0;
    while(first!=NULL)
        {
          iCount++;
          first=first->next;
        }
    return iCount ;
}
void InsertAtPos(PPNODE first,int iNo,int iPos)
{
    PNODE temp=NULL;
    PNODE newn=NULL;

    int i=0,iSize=0;

    iSize=Count(*first);
    if((iPos<1)|(iPos>iSize+1))
    {
        printf("Invalid position\n");
        return;
    }
    if(iPos==1)
    {
        InsertFirst(first,iNo);
    }
    else if(iPos==iSize+1)
    {
        InsertLast(first,iNo);
    }
    else
    {
        newn=(PNODE)malloc(sizeof(NODE));

        newn->data=iNo;
        newn->next=NULL;
        newn->prev=NULL;

        temp=*first;

        for(int i=1;i<iPos-1;i++)
        {
            temp=temp->next;
        }
        newn->next=temp->next;
        temp->next->prev=newn;  
        temp->next=newn;
        newn->prev=temp;
    }

}
void DeleteAtPos(PPNODE first,int iPos)
{
    PNODE temp=NULL;
    PNODE target=NULL;

    int i=0,iSize=0;

    iSize=Count(*first);
    if((iPos<1)|(iPos>iSize))
    {
        printf("Invalid position\n");
        return;
    }
    if(iPos==1)
    {
        DeleteFirst(first);
    }
    else if(iPos==iSize)
    {
        DeleteLast(first);
    }
    else
    {
        temp=*first;

        for(i=1;i<iPos-1;i++)
        {
            temp=temp->next;
        }
       target=temp->next;

       temp->next=target->next;
       target->next->prev=temp;
    
      free(target);
    }
}

int main()
{
    PNODE head=NULL;
    int iRet=0;

    InsertFirst(&head,51);
    InsertFirst(&head,21);
    InsertFirst(&head,11);
    InsertFirst(&head,9);

    Display(head);

    iRet=Count(head);
    printf("Enter numbers of node:  %d",iRet);

    InsertLast(&head,101);
    InsertLast(&head,111);
    InsertLast(&head,116);
    InsertLast(&head,200);


    Display(head);

    iRet=Count(head);
    printf("Enter numbers of node:  %d",iRet);

    DeleteFirst(&head);
    Display(head);

    DeleteLast(&head);
    Display(head);

    DeleteAtPos(&head,2);
    Display(head);

    iRet=Count(head);
    printf("Enter numbers of node:  %d",iRet);

    InsertAtPos(&head,105,3);
    Display(head);

    iRet=Count(head);
    printf("Enter numbers of node:  %d",iRet);
    
    return EXIT_SUCCESS;
    
}

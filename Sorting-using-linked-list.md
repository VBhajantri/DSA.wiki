# **C code for bubble sort using linked list**

#include<stdio.h><br>
#include<stdlib.h><br>

struct node<br>
{<br>
    int data;<br>
    struct node*next;<br>

};<br>
void random(int l, int h, int n);<br>
void add(struct node**head,int n);<br>
void delet(struct node**head);<br>
void display(struct node*head);<br>
void sort(struct node*head);<br>

int main()<br>
{<br>
     int l, h, n;<br>
    printf("enter range L-H and size\n");<br>
    scanf("%d%d%d", &l, &h, &n);<br>
    random(l, h, n);<br>
    char str[10];<br>
    int t;<br>
    FILE * fp=fopen("input.txt","r");<br>
    FILE * p=fopen("output.txt","w");<br>
    struct node * chead=NULL;<br>
    while(!feof(fp))<br>
    {<br>
        fscanf(fp,"%s",str);<br>
        t=atoi(str);<br>
        add(&head,t);<br>
    }<br>
    fclose(fp);<br>
    display(head);<br>
    printf("\n The random numbers of the file \n");<br>
    delet(&head);<br>
    display(head);<br>
    sort(head);<br>
    printf("\n\n Sorted list:\n");<br>
    display(head);<br>
    struct node*cur=head;<br>
    <br>
    while(cur)<br>
    {<br>
        fprintf(p,"%d ",cur->data);<br>
        cur=cur->next;<br>
    }<br>

<br>

}<br>
void sort(struct node*head)<br>
{
    struct node *i,*min;<br>
    struct node *j=NULL;<br>
    int si,temp;<br>
    do<br>
    {
        si=0;<br>
        i=head;<br>
        while(i->next!=j)<br>
        {<br>
            if(i->data>i->next->data)<br>
            {<br>
                temp=i->data;<br>
                i->data=i->next->data;<br>
                i->next->data=temp;<br>
                si=1;<br>
            }<br>
            i=i->next;<br>
        }<br>
        j=i;<br>
    }while(si);<br>
}<br>
void delet(struct node**head)<br>
{<br>
    struct node *cur=*head;<br>
    *head=(*cur).next;<br>
    free(cur);<br>
}<br>
void display(struct node*head)<br>
{<br>
    struct node*cur=head;<br>
    while(cur)<br>
    {<br>
        printf("%d ",cur->data);<br>
        cur=cur->next;<br>
    }<br>
}<br>
void random(int l, int h, int n)<br>
{<br>
    int i, r;<br>
    FILE *fp;<br>
    fp = fopen("input.txt", "w");<br>
    for (i = 0; i < n; i++)<br>
    {<br>
        r = rand() % (h - l) + l;<br>
        fprintf(fp, "%d\t", r);<br>
    }<br>
    fclose(fp);<br>
}<br>

void add(struct node**head,int t)<br>
{<br>
    struct node*p;<br>
    p=(struct node*)malloc(sizeof(struct node));<br>
    if(p==NULL)<br>
    {
        perror("space not available\n");<br>
        return;<br>
    }<br>
    p->data=t;<br>
    p->next=*head;<br>
<br>
    *head=p;<br>
}<br>


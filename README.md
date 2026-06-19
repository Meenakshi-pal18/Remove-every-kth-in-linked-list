/* Structure for Link list node
class Node {
  public:
    int data;
    Node* next;
    Node(int x) {
        data = x;
        next = nullptr;
    }
};
*/
class Solution {
  public:
    Node* deleteK(Node* head, int K) {
        // code here
        Node* curr=head;
        Node* prev=NULL;
        int cnt=1;
        while(curr){
            if(K==cnt){
                prev->next=curr->next;
                delete curr;
                curr=prev->next;
                cnt=1;
            }
          else{
           prev=curr;
            curr=curr->next;
            cnt++;
          }
        }
       return head;
    }
};

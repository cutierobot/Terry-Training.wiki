Just two things so far.  
 
1.  With your Persistence models, when you are specifying your navigation properties, use the "virtual" keyword.  For example, `public virtual ICollection<OrderLine> OrderLines {get; }`.   EF needs this for some reason or another.    
 
2.  In your TerryDbContext.cs you have a question about whether or not to specifically define the relationships.  From what I've read, it should not be needed if you are following correct naming conventions and have both sides covered, by that I mean:
 
 a) CustomerId and Customer as the navigation reference in Order.cs (this is the naming convention)<br/>
 b) public virtual ICollection Order {get; } in the Customer.cs file (this is the other side of the of point a, ensuring both classes in the one to many reference each other).
 
Of course, manually specifying it is just fine.  The way to test it really is the next step which is creating a Migration and creating the tables in the database.   First, comment out the explicit definition of the relationships, create a migration and build a database from that.  See if it works and the foreign keys are defined.  If they are not, then uncomment and do it again.
 
So once you have updated to include the "virtual" references, see if you can figure out Migrations and automatically creating the database.  I haven't done this for a while, but if I remember right, you manually create the migration, and update your Program.cs file to run them against the database.  Good luck.
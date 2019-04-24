This wiki page...

# Context

# Slice management

# Slice instance management

# Slice connection

- GET vims (i pass no payload)  --> still not done, working on it
- create networks  (I have the payload ready to pass you)
- delete networks (I have the payload ready to pass you)


you are right, it keeps the structure

tng-gtk-sp:5000/slice/networks

09:43
ok, it's a GET, a POST and a DELETE on .../slices/networks

ok?
and the payload is... an array of ids?

Pol, 09:43
perfect!


Pol, 09:46
paylod for...


GET (working on it)
--> payload = null  / return = json

POST/DELETE (they are ready to be used and pass you the payload)
--> payload = json  / return = json

09:46
yes, I know it'll be in JSON, but with whcih content?

Pol, 09:46
this is the pyaload for the POST and DELETE
{
  'instance_id': '3bc6842e-a550-41ff-8048-7cf63f1bacb4',
  'vim_list': [
    {
      'virtual_links': [
        {
          'access': True,
          'id': '24apr_1.mgmt.net.d0637f85-c983-48e8-9518-0623b36bff3f'
        },
        {
          'access': True,
          'id': '24apr_1.data-east.net.73c74ad8-59a9-4633-9e45-9bee0ff2531f'
        },
        {
          'access': True,
          'id': '24apr_1.data_west.net.7cebbd12-b0e2-41a9-a54b-379e80e64eb4'
        }
      ],
      'uuid': 'f599bebe-0866-4e1c-b9a5-406e3a67baf7'
    }
  ]
}

pass it to the IA


# Database Schema

## `users`
<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>username</td>
      <td>string</td>
      <td>not null, indexed, unique</td>
    </tr>
    <tr>
      <td>name</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>email</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>profile_url</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>password_digest</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>session_token</td>
      <td>string</td>
      <td>not null, indexed, unique</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
  <li>index on username, unique: true</li>
  <li>index on session_token, unique: true</li>
</ul>

## `photos`

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key, unique</td>
    </tr>
    <tr>
      <td>img_url</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>description</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>artist_id</td>
      <td>integer</td>
      <td>not null, indexed, foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
  <li>author_id references users</li>
  <li>index on artist_id</li>
</ul>


## `follows`

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>follower_id</td>
      <td>integer</td>
      <td>not null, indexed, foreign key</td>
    </tr>
    <tr>
      <td>followee_id</td>
      <td>integer</td>
      <td>not null, indexed, foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
  <li>follower_id references users</li>
  <li>follwee_id references users</li>
  <li>index on follower_id, unique: true</li>
  <li>index on followee_id, unique: true</li>
</ul>

## `likes`

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>liker_id</td>
      <td>integer</td>
      <td>not null, indexed, foreign key</td>
    </tr>
    <tr>
      <td>photo_id</td>
      <td>integer</td>
      <td>not null, indexed, foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
  <li>liker_id references users</li>
  <li>photo_id references photos</li>
  <li>index on liker_id, unique: true</li>
  <li>index on photo_id, unique: true</li>
</ul>

## `comments`

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>author_id</td>
      <td>integer</td>
      <td>not null, indexed, foreign key</td>
    </tr>
    <tr>
      <td>photo_id</td>
      <td>integer</td>
      <td>not null, indexed, foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
  <li>author_id references users</li>
  <li>photo_id references photos</li>
</ul>
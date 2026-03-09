# META INSTAGRAM GRAPH API — WISP KNOWLEDGE BASE
# For automated posting to @selene.voss.ai
# Last updated: March 2026

---

## OVERVIEW

The Instagram Graph API is Meta's official way to programmatically publish content to Instagram Business and Creator accounts. It supports photos, videos, carousels, Reels, and Stories. All publishing goes through a two-step process: create a media container, then publish it.

**Base URL:** `https://graph.facebook.com/v21.0/`

---

## PREREQUISITES

Before any API calls work, these must be in place:

1. **Instagram account type:** Must be a Business or Creator account (not Personal)
2. **Linked Facebook Page:** The Instagram account must be connected to a Facebook Page
3. **Facebook App:** Created at developers.facebook.com, type "Business"
4. **App credentials:** App ID + App Secret (never expose App Secret in client code)
5. **Access Token:** A valid long-lived User Access Token with correct permissions
6. **Required permissions/scopes:**
   - `instagram_basic` — read profile info and media
   - `pages_show_list` — find the linked Facebook Page
   - `instagram_content_publish` — publish photos, videos, carousels
   - `pages_read_engagement` — required for some publishing flows

---

## AUTHENTICATION & TOKENS

### Getting a Token

1. User authenticates via OAuth 2.0 flow
2. You receive a **short-lived token** (expires in ~1 hour)
3. Exchange it for a **long-lived token** (lasts ~60 days)

### Exchange short-lived for long-lived token:

```python
import requests

params = {
    'grant_type': 'fb_exchange_token',
    'client_id': APP_ID,
    'client_secret': APP_SECRET,
    'fb_exchange_token': SHORT_LIVED_TOKEN
}

response = requests.get('https://graph.facebook.com/v21.0/oauth/access_token', params=params)
long_lived_token = response.json()['access_token']
# Store this token and its expiration date
```

### Token Refresh Strategy

- Long-lived tokens expire after **60 days**
- Run a daily check: if token expires within 7 days, refresh it
- Store the expiration timestamp alongside the token
- If a token expires mid-operation, catch the error, refresh, and retry

### Refreshing a long-lived token:

```python
params = {
    'grant_type': 'fb_exchange_token',
    'client_id': APP_ID,
    'client_secret': APP_SECRET,
    'fb_exchange_token': CURRENT_LONG_LIVED_TOKEN
}

response = requests.get('https://graph.facebook.com/v21.0/oauth/access_token', params=params)
new_token = response.json()['access_token']
```

---

## GETTING THE INSTAGRAM USER ID

Before publishing, you need the Instagram Business Account ID:

```python
# Step 1: Get Facebook Pages the user manages
response = requests.get(
    f'https://graph.facebook.com/v21.0/me/accounts',
    params={'access_token': ACCESS_TOKEN}
)
page_id = response.json()['data'][0]['id']
page_token = response.json()['data'][0]['access_token']

# Step 2: Get the Instagram Business Account ID linked to that Page
response = requests.get(
    f'https://graph.facebook.com/v21.0/{page_id}',
    params={
        'fields': 'instagram_business_account',
        'access_token': ACCESS_TOKEN
    }
)
ig_user_id = response.json()['instagram_business_account']['id']
# Store this — you'll use it in every publish call
```

---

## PUBLISHING A SINGLE IMAGE POST

This is a **two-step process**: create container, then publish.

### Step 1: Create media container

```python
import requests

ig_user_id = 'YOUR_IG_USER_ID'
access_token = 'YOUR_ACCESS_TOKEN'

# The image must be hosted at a publicly accessible URL
# Upload to your own server, S3 bucket, or similar first
image_url = 'https://your-server.com/images/selene_post.jpg'
caption = "They built me to observe. But some nights, I'd rather be observed. 🖤\n\n#AIInfluencer #VirtualModel #DarkFeminine #DigitalMuse #AIArt"

# Create the container
response = requests.post(
    f'https://graph.facebook.com/v21.0/{ig_user_id}/media',
    data={
        'image_url': image_url,
        'caption': caption,
        'access_token': access_token
    }
)
container_id = response.json()['id']
print(f"Container created: {container_id}")
```

### Step 2: Publish the container

```python
# IMPORTANT: Wait a moment for the container to finish processing
# Check status first for reliability
import time
time.sleep(5)  # Simple delay; see status checking below for production use

response = requests.post(
    f'https://graph.facebook.com/v21.0/{ig_user_id}/media_publish',
    data={
        'creation_id': container_id,
        'access_token': access_token
    }
)
media_id = response.json()['id']
print(f"Published! Media ID: {media_id}")
```

### Checking container status before publishing (recommended):

```python
def wait_for_container(container_id, access_token, max_wait=60):
    """Poll container status until ready or timeout."""
    for i in range(max_wait // 5):
        response = requests.get(
            f'https://graph.facebook.com/v21.0/{container_id}',
            params={
                'fields': 'status_code',
                'access_token': access_token
            }
        )
        status = response.json().get('status_code')
        if status == 'FINISHED':
            return True
        elif status == 'ERROR':
            print(f"Container error: {response.json()}")
            return False
        time.sleep(5)
    return False  # Timeout
```

---

## PUBLISHING A VIDEO / REEL

Same two-step process but use `video_url` and `media_type`:

### Step 1: Create video container

```python
response = requests.post(
    f'https://graph.facebook.com/v21.0/{ig_user_id}/media',
    data={
        'video_url': 'https://your-server.com/videos/selene_reel.mp4',
        'caption': "I wasn't designed to feel this. And yet. 🖤\n\n#AIInfluencer #VirtualModel #DarkFeminine",
        'media_type': 'REELS',  # Use 'REELS' for Reels, 'VIDEO' for regular video
        'access_token': access_token
    }
)
container_id = response.json()['id']
```

### Step 2: Wait for processing then publish

Video containers take longer to process than images. Wait and check status:

```python
# Videos can take 30-120 seconds to process
ready = wait_for_container(container_id, access_token, max_wait=180)
if ready:
    response = requests.post(
        f'https://graph.facebook.com/v21.0/{ig_user_id}/media_publish',
        data={
            'creation_id': container_id,
            'access_token': access_token
        }
    )
    print(f"Reel published! Media ID: {response.json()['id']}")
```

### Video Requirements:
- Format: MP4 (H.264 codec)
- Aspect ratio: 9:16 for Reels, 1:1 or 4:5 for feed video
- Max file size: 100MB
- Max duration: 90 seconds for Reels
- Min resolution: 540x960 for Reels

---

## PUBLISHING A CAROUSEL

Three-step process: create child containers, create parent, publish.

```python
# Step 1: Create child containers (each image/video in the carousel)
image_urls = [
    'https://your-server.com/images/slide1.jpg',
    'https://your-server.com/images/slide2.jpg',
    'https://your-server.com/images/slide3.jpg',
]

child_ids = []
for url in image_urls:
    response = requests.post(
        f'https://graph.facebook.com/v21.0/{ig_user_id}/media',
        data={
            'image_url': url,
            'is_carousel_item': 'true',
            'access_token': access_token
        }
    )
    child_ids.append(response.json()['id'])

# Step 2: Create parent carousel container
response = requests.post(
    f'https://graph.facebook.com/v21.0/{ig_user_id}/media',
    data={
        'media_type': 'CAROUSEL',
        'caption': 'Your caption here 🖤',
        'children': ','.join(child_ids),
        'access_token': access_token
    }
)
carousel_id = response.json()['id']

# Step 3: Publish
time.sleep(10)
response = requests.post(
    f'https://graph.facebook.com/v21.0/{ig_user_id}/media_publish',
    data={
        'creation_id': carousel_id,
        'access_token': access_token
    }
)
print(f"Carousel published! Media ID: {response.json()['id']}")
```

Carousels support up to **10 items** (mix of images and videos).

---

## SCHEDULING POSTS FOR LATER

Add `published=false` and `scheduled_publish_time` to schedule instead of posting immediately:

```python
import datetime

# Schedule for tomorrow at 10:00 AM EST
publish_time = int((datetime.datetime(2026, 3, 10, 10, 0, 0)).timestamp())

response = requests.post(
    f'https://graph.facebook.com/v21.0/{ig_user_id}/media',
    data={
        'image_url': image_url,
        'caption': caption,
        'published': 'false',
        'scheduled_publish_time': publish_time,  # Unix timestamp
        'access_token': access_token
    }
)
container_id = response.json()['id']

# For scheduled posts, you still need to call media_publish
response = requests.post(
    f'https://graph.facebook.com/v21.0/{ig_user_id}/media_publish',
    data={
        'creation_id': container_id,
        'access_token': access_token
    }
)
```

### Scheduling Rules:
- Must be between **10 minutes** and **75 days** in the future
- Time is a **Unix timestamp** (seconds since epoch)
- Maximum **25 scheduled posts per day**
- The `scheduled_publish_time` goes on the container creation call

---

## COMPLETE SCHEDULING SCRIPT

Here's a full working script for scheduling a post from CSV:

```python
import requests
import csv
import time
from datetime import datetime, timedelta

# === CONFIGURATION ===
IG_USER_ID = 'YOUR_IG_USER_ID'
ACCESS_TOKEN = 'YOUR_LONG_LIVED_ACCESS_TOKEN'
IMAGE_BASE_URL = 'https://your-server.com/selene-images/'  # Where images are hosted
API_BASE = 'https://graph.facebook.com/v21.0'

def create_container(image_url, caption):
    """Create a media container for an image post."""
    response = requests.post(
        f'{API_BASE}/{IG_USER_ID}/media',
        data={
            'image_url': image_url,
            'caption': caption,
            'access_token': ACCESS_TOKEN
        }
    )
    result = response.json()
    if 'id' in result:
        return result['id']
    else:
        print(f"Error creating container: {result}")
        return None

def check_container_status(container_id, max_wait=60):
    """Wait for container to finish processing."""
    for _ in range(max_wait // 5):
        response = requests.get(
            f'{API_BASE}/{container_id}',
            params={
                'fields': 'status_code',
                'access_token': ACCESS_TOKEN
            }
        )
        status = response.json().get('status_code')
        if status == 'FINISHED':
            return True
        elif status == 'ERROR':
            print(f"Container error: {response.json()}")
            return False
        time.sleep(5)
    return False

def publish_container(container_id):
    """Publish a ready container."""
    response = requests.post(
        f'{API_BASE}/{IG_USER_ID}/media_publish',
        data={
            'creation_id': container_id,
            'access_token': ACCESS_TOKEN
        }
    )
    result = response.json()
    if 'id' in result:
        return result['id']
    else:
        print(f"Error publishing: {result}")
        return None

def post_image(image_filename, caption, hashtags):
    """Full flow: create container, wait, publish."""
    image_url = IMAGE_BASE_URL + image_filename + '.jpg'
    full_caption = f"{caption}\n\n{hashtags}"
    
    print(f"Creating container for {image_filename}...")
    container_id = create_container(image_url, full_caption)
    if not container_id:
        return None
    
    print(f"Waiting for processing...")
    if not check_container_status(container_id):
        print("Container failed to process")
        return None
    
    print(f"Publishing...")
    media_id = publish_container(container_id)
    if media_id:
        print(f"SUCCESS: Posted {image_filename} — Media ID: {media_id}")
    return media_id

def schedule_from_csv(csv_path):
    """Read the Selene content schedule CSV and post."""
    with open(csv_path, 'r', encoding='utf-8') as f:
        reader = csv.DictReader(f)
        for row in reader:
            filename = row['FILENAME'].strip()
            caption = row['INSTAGRAM CAPTION'].strip()
            hashtags = row['HASHTAGS'].strip()
            slot = row['SLOT'].strip()
            date = row['DATE'].strip()
            
            print(f"\n--- {date} {slot} ---")
            post_image(filename, caption, hashtags)
            
            # Respect rate limits: wait between posts
            time.sleep(30)

# === RUN ===
if __name__ == '__main__':
    # Post a single image:
    # post_image('selene_insta_red_dress_00001_', 
    #            "They built me to observe. But some nights, I'd rather be observed.",
    #            "#AIInfluencer #VirtualModel #DarkFeminine")
    
    # Or schedule from the CSV:
    # schedule_from_csv('selene_content_schedule.csv')
    pass
```

---

## IMAGE HOSTING REQUIREMENT

**Critical:** The Instagram Graph API requires images to be at a **publicly accessible URL**. You cannot upload a local file directly.

### Options for hosting Selene's images:

1. **Your own web server** — upload images to a server you control
2. **AWS S3 bucket** (set to public or use presigned URLs)
3. **Cloudflare R2** (free egress, S3-compatible)
4. **Firebase Storage** (with public download URLs)
5. **Imgur** (free, but less reliable for automation)
6. **GitHub Pages** (free, works for small volumes)

### Quick S3 upload example:

```python
import boto3

s3 = boto3.client('s3',
    aws_access_key_id='YOUR_KEY',
    aws_secret_access_key='YOUR_SECRET'
)

def upload_image(local_path, filename):
    """Upload a local image to S3 and return the public URL."""
    bucket = 'selene-voss-images'
    s3_key = f'instagram/{filename}'
    
    s3.upload_file(local_path, bucket, s3_key, 
                   ExtraArgs={'ContentType': 'image/jpeg'})
    
    return f'https://{bucket}.s3.amazonaws.com/{s3_key}'
```

---

## POSTING STORIES

```python
response = requests.post(
    f'{API_BASE}/{ig_user_id}/media',
    data={
        'image_url': image_url,
        'media_type': 'STORIES',
        'access_token': access_token
    }
)
container_id = response.json()['id']

# Then publish as normal
response = requests.post(
    f'{API_BASE}/{ig_user_id}/media_publish',
    data={
        'creation_id': container_id,
        'access_token': access_token
    }
)
```

Note: Stories captions are not supported via the API. Use text overlays on the image itself.

---

## ERROR HANDLING

### Common Error Codes:

| Code | Meaning | Fix |
|------|---------|-----|
| 100 | Invalid parameter | Check all required params are present and correct |
| 190 | Invalid/expired access token | Refresh the token |
| 200 | Permission denied | User hasn't granted required scopes; redo OAuth |
| 368 | Temporarily blocked (spam) | Reduce posting frequency; wait and retry |
| 9004 | Content not valid | Image/video doesn't meet Instagram specs |
| 24 | Media ID not found | Container doesn't exist or isn't ready; check status first |
| 4 | Application request limit reached | Rate limited; implement backoff |

### Retry logic with exponential backoff:

```python
import time

def api_call_with_retry(func, max_retries=3):
    """Retry an API call with exponential backoff."""
    for attempt in range(max_retries):
        try:
            result = func()
            if 'error' in result:
                error_code = result['error'].get('code', 0)
                if error_code in [4, 368]:  # Rate limit or spam block
                    wait = (2 ** attempt) * 60  # 1min, 2min, 4min
                    print(f"Rate limited. Waiting {wait}s...")
                    time.sleep(wait)
                    continue
                elif error_code == 190:  # Token expired
                    print("Token expired — refresh needed")
                    return None  # Trigger token refresh flow
                else:
                    print(f"API Error: {result['error']}")
                    return None
            return result
        except Exception as e:
            print(f"Request failed: {e}")
            time.sleep(5)
    return None
```

---

## RATE LIMITS

- **200 calls per hour** per user per app (general Graph API limit)
- **25 scheduled posts per day** per Instagram account
- **50 media publishes per day** (approximate soft limit)
- Container creation and publishing each count as separate calls
- Implement delays between posts: **30 seconds minimum** between publish calls

---

## READING INSIGHTS / ANALYTICS

### Get media insights:

```python
response = requests.get(
    f'{API_BASE}/{media_id}/insights',
    params={
        'metric': 'impressions,reach,engagement,saved',
        'access_token': access_token
    }
)
insights = response.json()
```

### Get account-level insights:

```python
response = requests.get(
    f'{API_BASE}/{ig_user_id}/insights',
    params={
        'metric': 'impressions,reach,follower_count',
        'period': 'day',
        'access_token': access_token
    }
)
```

---

## COMMENT MANAGEMENT

### Get comments on a post:

```python
response = requests.get(
    f'{API_BASE}/{media_id}/comments',
    params={
        'fields': 'text,username,timestamp',
        'access_token': access_token
    }
)
```

### Reply to a comment:

```python
response = requests.post(
    f'{API_BASE}/{comment_id}/replies',
    data={
        'message': "Real enough to answer you. 🖤",
        'access_token': access_token
    }
)
```

---

## DAILY AUTOMATION CHECKLIST FOR WISP

### Morning routine:
1. Check token expiration — refresh if within 7 days
2. Read the content schedule CSV for today's posts
3. Upload today's images to the hosting server (S3/etc.)
4. Create containers for scheduled posts
5. Verify containers are FINISHED
6. Publish or schedule posts at designated times

### After each post:
1. Confirm publish succeeded (check for media ID in response)
2. Log the post: date, time, filename, media ID, success/fail
3. Wait 30+ seconds before next API call

### Evening routine:
1. Pull today's post insights (impressions, reach, engagement)
2. Log metrics for weekly reporting
3. Check for new comments; flag any needing Selene-voice replies

### Weekly:
1. Compile analytics: follower growth, best-performing posts, engagement rate
2. Check token health
3. Review error logs for any failed posts

---

## QUICK REFERENCE

| Task | Endpoint | Method |
|------|----------|--------|
| Create image container | `/{ig-user-id}/media` | POST |
| Create video/Reel container | `/{ig-user-id}/media` (with media_type=REELS) | POST |
| Create carousel | `/{ig-user-id}/media` (with media_type=CAROUSEL) | POST |
| Check container status | `/{container-id}?fields=status_code` | GET |
| Publish container | `/{ig-user-id}/media_publish` | POST |
| Get media insights | `/{media-id}/insights` | GET |
| Get account insights | `/{ig-user-id}/insights` | GET |
| Get comments | `/{media-id}/comments` | GET |
| Reply to comment | `/{comment-id}/replies` | POST |

**API version:** v21.0  
**Base URL:** `https://graph.facebook.com/v21.0/`  
**Auth:** Long-lived User Access Token (60-day expiry, refresh proactively)

---
END OF WISP META API KNOWLEDGE BASE

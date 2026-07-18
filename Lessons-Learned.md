# Lessons Learned

## Skills Acquired

During this project, I gained hands-on experience with:

- Amazon S3
- Static Website Hosting
- Bucket Policy configuration
- Block Public Access settings
- Website deployment on AWS
- Technical documentation using Markdown
- Git and GitHub project organization

---

## Challenges Faced

### Issue

The Bucket Policy could not be applied because Block Public Access was enabled for the bucket.

### Resolution

Disabled Block Public Access and successfully applied the Bucket Policy, allowing public access to the hosted website.

---

## Key Takeaways

- Amazon S3 can host static websites without a traditional web server.
- Bucket Policies define permissions for accessing S3 objects.
- Block Public Access settings override Bucket Policies.
- Documentation is an essential part of every cloud project.
- Organizing project files improves maintainability and readability.

---

## Future Enhancements

This project can be further improved by:

- Configuring HTTPS using Amazon CloudFront.
- Using AWS Certificate Manager (ACM) for SSL certificates.
- Registering a custom domain with Amazon Route 53.
- Enabling monitoring through Amazon CloudWatch.
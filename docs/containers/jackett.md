---
hide:
  - toc
title: hotio/jackett
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/jackett){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/jackett){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/jackett/jackett){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18674" onclick="CopyToClipboard('tag18674');return false;" class="tag-decoration">release</div><div id="tag16921" onclick="CopyToClipboard('tag16921');return false;" class="tag-decoration">release-8109dec</div><div id="tag17706" onclick="CopyToClipboard('tag17706');return false;" class="tag-decoration">release-0.25.407</div><div id="tag31813" onclick="CopyToClipboard('tag31813');return false;" class="tag-decoration">release-v0</div><div id="tag14730" onclick="CopyToClipboard('tag14730');return false;" class="tag-decoration">release-v0.25</div><div id="tag5493" onclick="CopyToClipboard('tag5493');return false;" class="tag-decoration">release-v0.25.407</div></td><td>Releases</td><td><a href="https://github.com/hotio/jackett/commit/8109dec9cdebe03763f8615e68d0c7e401d1d009" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/53116932626" target="_blank">2027-01-01 09:05:14</a></td></tr>
<tr><td><div id="tag28771" onclick="CopyToClipboard('tag28771');return false;" class="tag-decoration">testing</div><div id="tag26922" onclick="CopyToClipboard('tag26922');return false;" class="tag-decoration">testing-944aa35</div><div id="tag7282" onclick="CopyToClipboard('tag7282');return false;" class="tag-decoration">testing-0.25.436</div><div id="tag23207" onclick="CopyToClipboard('tag23207');return false;" class="tag-decoration">testing-v0</div><div id="tag21399" onclick="CopyToClipboard('tag21399');return false;" class="tag-decoration">testing-v0.25</div><div id="tag21038" onclick="CopyToClipboard('tag21038');return false;" class="tag-decoration">testing-v0.25.436</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/jackett/commit/944aa35b9ad45806a9a29e6cb099959e0950b897" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/jackett/actions/runs/53293460584" target="_blank">2027-01-02 11:51:57</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="jackett" \
        -p 9117:9117 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9117/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/jackett
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      jackett:
        container_name: jackett
        image: ghcr.io/hotio/jackett
        ports:
          - "9117:9117"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9117/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
